# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_filter.h

Source group: `group-002434-6539f8699229`
Grouped report: `Docs/researches/groups/group-002434-6539f8699229_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_filter.h`
Purpose: small public header exposing the filter subsystem entry points used elsewhere in the driver.

Important symbols/configuration:
- `WORD_MASK` is the local constant used for full-width TCB word writes.
- Declares async reply handlers `filter_rpl()`, `hash_filter_rpl()`, `hash_del_filter_rpl()`.
- Declares lifecycle helpers `set_filter_wr()`, `delete_filter()`, `clear_filter()`, `clear_all_filters()`, `writable_filter()`.
- Declares feature helpers `init_hash_filter()` and `is_filter_exact_match()`.
- Also exposes ethtool filter init/cleanup hooks.

Dependencies/integration:
- Includes only `t4_msg.h`; relies on other translation units to already know `struct adapter`, `struct filter_entry`, and `struct ch_filter_specification`.
- Used by `cxgb4_main.c` to route FW-event CPLs into filter reply handlers and to clear filters during teardown.

Risks:
- This header is intentionally thin; type coupling is implicit, so include ordering matters.
- Public API spans both synchronous policy helpers and low-level async completion handlers, which makes the subsystem boundary broad.

Study notes:
- Treat this header as the map of cross-file filter integration points; the implementation details all live in `cxgb4_filter.c`.
