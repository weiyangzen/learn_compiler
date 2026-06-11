# Research: sources/bpf-next/drivers/usb/host/ehci-dbg.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-dbg.c`
- Purpose: EHCI debug/inspection helpers, primarily behind `CONFIG_DYNAMIC_DEBUG`, plus debugfs views for schedules, bandwidth, and registers.
- Important symbols/config: register decoders (`dbg_hcs_params`, `dbg_hcc_params`, `dbg_*_buf`), object dumpers (`dbg_qtd`, `dbg_qh`, `dbg_itd`, `dbg_sitd`), `debug_buffer`, and debugfs file ops for `async`, `bandwidth`, `periodic`, and `registers`.
- Dependencies/integration: directly included by `ehci-hcd.c`; reads EHCI internal structures such as QHs/QTDs/ITDs and bandwidth tables under `ehci->lock`; publishes under `debugfs` root `ehci`.
- Risks: debug output walks live scheduler state and relies on lock discipline and bounded buffers; only compiled fully with `CONFIG_DYNAMIC_DEBUG`, otherwise stubs collapse to no-ops.
- Study notes: useful for understanding EHCI data structures because it mirrors the in-memory graph the core scheduler manipulates.
