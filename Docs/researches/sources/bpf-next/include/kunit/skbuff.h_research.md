# Research: sources/bpf-next/include/kunit/skbuff.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kunit/skbuff.h`
- Purpose: small KUnit convenience layer for `sk_buff` allocation/free with automatic test cleanup.
- Important symbols/configuration: `kunit_action_kfree_skb()` is the deferred action target; `kunit_zalloc_skb()` allocates with `alloc_skb()`, zero-fills/pads via `skb_pad()`, and registers cleanup using `kunit_add_action_or_reset()`; `kunit_kfree_skb()` releases immediately via `kunit_release_action()`.
- Dependencies/integration: builds on the deferred-action API in `kunit/resource.h` and normal networking `skbuff.h` helpers.
- Risks: if `skb_pad()` fails, the header returns `NULL` without visible local cleanup of the partially allocated skb, so the expectation is that `skb_pad()` handles failure semantics correctly; only skbs registered through this helper should be freed with `kunit_kfree_skb()`.
- Study notes: the “zalloc” behavior is achieved by padding the full requested length, not by a dedicated zeroing allocator.
