# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/Kconfig

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/Kconfig`
- Purpose: build-time feature selection for the `wil6210` 60 GHz driver and its optional debug/tracing modes.
- Important symbols/config: `CONFIG_WIL6210`, `CONFIG_WIL6210_ISR_COR`, `CONFIG_WIL6210_TRACING`, `CONFIG_WIL6210_DEBUGFS`; hard dependencies on `CFG80211`, `PCI`, and optional `EVENT_TRACING` / `DEBUG_FS`.
- Dependencies/integration: drives object inclusion in the Makefile and changes runtime behavior, notably ISR register clear mode.
- Risks/study notes: `WIL6210_ISR_COR` is not cosmetic; it changes register semantics between clear-on-read and write-1-to-clear, which matters for debug workflows.
