# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/rx.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/rx.h`
- Purpose: wl1251 RX-path constants and RX descriptor ABI.
- Important symbols/config: `struct wl1251_rx_descriptor` defines the packed firmware RX metadata layout; macros describe alignment, PLCP header length, packet ID extraction, and descriptor flags such as FCS/decrypt/MIC indicators.
- Dependencies/integration: included by `wl1251.h` and `rx.c`; the structure layout is bus/firmware ABI critical.
- Risks/study notes: comments document target-side semantics but not host validation; malformed firmware data can directly influence allocation length, signal/noise reporting, and rate selection.
