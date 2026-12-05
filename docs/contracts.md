# tda runtime checks

Hardened keeps checks implemented with `TDA_EXPECT` active in Release. An operation
can mix these checks with plain `assert`, so coverage depends on the individual
precondition. `TDA_CHECK` stays active in every build.

## Checks by operation

| Precondition or invariant | Where it is checked | Check | Active in Hardened Release |
|---|---|---|---|
| Index is in bounds | `tda_vec_get`, `tda_span_get` | `TDA_EXPECT` | Yes |
| Vector has an element to remove | `tda_vec_pop` | `TDA_EXPECT` | Yes |
| Index and count fit the original view | `tda_span_sub`, `tda_span_sub_mut` | `TDA_EXPECT` | Yes |
| A nonempty span has data, its layout describes a type, and its data is aligned | `tda_span_from_data`, `tda_span_from_data_mut`, `TDA_SPAN_ASSERT` | `TDA_EXPECT` | Yes |
| Input and output spans are disjoint | `tda_span_copy_if` | `TDA_EXPECT` | Yes |
| The allocated block meets the requested alignment | Return from the allocator hook in `tda_alloc` | `TDA_EXPECT` | Yes |
| Requested alignment is a power of two | Input layout in `tda_alloc` | `assert` | No |
| The node belongs to the list | `tda_list_remove_node` | `assert` | No |
| The predicate pointer is nonnull | `tda_span_copy_if` | `assert` | No |

Span checks cover the fields in the view. The caller must provide live storage large
enough for the stated number of elements. List membership requires walking the list,
so that check runs in Debug only.

When selected, the debug allocator reports misuse such as double frees and writes
beyond a block in every build. Allocation failure on a valid request is returned
through the operation's normal result, such as a null pointer from `tda_alloc` or
`TDA_STATUS_ERR_NO_MEM` from a fallible container operation.
