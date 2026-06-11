# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/traces.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/traces.h`
- Defines Linux tracepoints for the `wfx` driver: HIF message send/receive, MMIO-style register I/O, piggyback control words, BH stats, TX stats, and queue occupancy.
- The large enum/macro blocks (`_hif_msg_list`, `_hif_mib_list`, `wfx_reg_list_enum`) exist to satisfy `TRACE_DEFINE_ENUM()` plus `__print_symbolic()` formatting; this is trace infrastructure glue rather than runtime logic.
- `DECLARE_EVENT_CLASS(hif_data)` captures parsed HIF headers, optional MIB IDs for `READ_MIB`/`WRITE_MIB`, and up to 128 payload bytes. `io_data`/`io_data32` do the same for register/buffer access.
- Depends on `bus.h`, `hif_api_cmd.h`, `hif_api_mib.h`, and mac80211 types for queue and rate interpretation. The `queues_stats` event also depends on `struct wfx_dev`, `struct wfx_vif`, `struct wfx_queue`, and `wvif_iterate()`.
- Integration role: this header is the observability surface for the WFX driver. The `_trace_*` macros give call sites a shorter API while keeping tracepoint generation centralized here.
- Risks/study notes: `tx_stats` hard-codes a `hw_rate[]` mapping with a “keep sync with wfx_rates in main.c” comment, so rate decode can silently drift. Buffer-length math in trace assignments assumes valid HIF lengths and correct header sizing.
