# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/notif.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/notif.c`
- Purpose: central firmware-notification dispatch table plus async-notification queueing, validation, cancellation, and a few local handlers.
- Important structure/macros: `CMD_VERSIONS`/`CMD_VER_ENTRY` define per-notification ABI size/version expectations; `RX_HANDLER_*` macros declare dispatch entries, context (`SYNC` vs `ASYNC`), object ownership, and optional cancellation or validation; `DEFINE_SIMPLE_CANCELLATION` auto-generates object-id matching helpers.
- Handler table: `iwl_mld_rx_handlers[]` maps wide firmware command IDs to specific `iwl_mld_handle_*` functions, including EMLSR, ROC, scan, BT coexistence, NAN, timing, stats, and PHY/temperature notifications. Manifest order here matters for hot-path lookup performance.
- Validation and ABI role: `iwl_mld_notif_is_valid()` asks firmware for advertised notification version and checks payload length against the matching struct size. This is an important binary-compatibility gate between firmware and driver.
- Async pipeline: `iwl_mld_rx_notif()` executes sync handlers inline or steals the RX page into `iwl_async_handler_entry`, links it into `async_handlers_list`, and schedules `async_handlers_wk`; `iwl_mld_async_handlers_wk()` drains the list locklessly after splicing.
- Risks/study notes: dispatch is a linear scan over the handler table. Async ordering is intentionally weaker than RX ordering; comments explicitly note a later sync notification may run before an earlier async one. Object-based cancellation only applies to async handlers.
