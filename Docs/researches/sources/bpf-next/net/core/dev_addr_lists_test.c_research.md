# Research: sources/bpf-next/net/core/dev_addr_lists_test.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/dev_addr_lists_test.c`
- Purpose: KUnit coverage for address list semantics, especially refcount/sync interactions and the newer snapshot/reconcile path used by async RX-mode updates.
- Test harness: allocates and registers a dummy Ethernet device in `dev_addr_test_init()`, stores per-test state in `dev_addr_test_priv`, and uses callback shims `dev_addr_test_sync()` / `dev_addr_test_unsync()` to record which synthetic addresses were pushed to or removed from “hardware”.
- Main coverage areas: basic `dev_addr_set`/`eth_hw_addr_set`; add/delete semantics for primary addresses; refusal to delete the main address when it is the only reference; exclusive UC add behavior; and a series of snapshot tests covering concurrent removal, re-add during unsync, and independent address churn.
- Integration role: validates invariants of `dev_addr_lists.c` without needing a real driver. The snapshot tests specifically document intended behavior of `__hw_addr_list_snapshot()` plus `__hw_addr_list_reconcile()`.
- Dependencies/config: KUnit infrastructure, RTNL locking in tests, `alloc_etherdev()`/`register_netdev()`, and the exported-for-KUnit helpers from the implementation.
- Risks/study notes: several assertions rely on the synthetic-address convention “all bytes equal and first byte < 31”. The benchmark is marked `KUNIT_CASE_SLOW` and measures snapshot overhead for 1024 UC entries, useful for performance regression tracking rather than correctness.
