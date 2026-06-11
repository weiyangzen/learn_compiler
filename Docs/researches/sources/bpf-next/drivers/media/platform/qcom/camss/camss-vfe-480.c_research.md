# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-480.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-480.c`
- Purpose: Titan 480 / SM8250 VFE backend for v2-style RDI capture, with hardcoded RDI write-master and comp-group mapping, direct bus-writer setup, and a bus-top IRQ path.
- Important symbols: `RDI_WM(n)` and `RDI_COMP_GROUP(n)` translate logical RDI indices into hardware clients/groups; `vfe_wm_start()/stop()/update()` program the selected bus client; `vfe_enable_irq()` accumulates bus IRQ masks for currently reserved/on outputs; `vfe_isr()` handles reset ack and bus IRQ status.
- Dependencies/integration: exported via `vfe_ops_480`; relies on generic `vfe_enable_v2()`/`vfe_disable()` and direct calls to shared `vfe_buf_done()` from the ISR rather than a backend-specific completion routine.
- Risks/study notes: `vfe_isr_read()`, `vfe_violation_read()`, and `vfe_buf_done_480()` are explicit no-ops, so this backend expects the generic path to bypass them; IRQ setup is line-state dependent and only covers `MAX_VFE_OUTPUT_LINES`, reinforcing that visible support is RDI-only rather than full port coverage.
