# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-680.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-680.c`
- Purpose: minimal VFE/IFE v680 backend for RDI capture on recent hardware, configuring write clients and delegating register-update synchronization to shared CAMSS logic.
- Important symbols: `RDI_WM(n)` maps logical RDI lines to full or lite write-master numbering; `vfe_wm_start()` programs image geometry, MMU prefetch, frame increment, no-drop IRQ patterns, then enables the write client; `vfe_reg_update()`/`clear()` call `camss_reg_update(...)` instead of poking a local register.
- Dependencies/integration: exported via `vfe_ops_680`; uses shared `vfe_enable_v2()`/`vfe_disable()`, common buffer queue/flush helpers, and an external `camss_reg_update()` mechanism not shown here.
- Risks/study notes: `vfe_global_reset()` does not touch hardware and just completes the reset event; `vfe_isr()` is a stub and `vfe_wm_start()` explicitly disables IRQs, so visible operation is “fire-and-forget” RDI programming with completion presumably handled elsewhere; this file is intentionally narrow and is best read as a thin hardware shim, not a full VFE implementation.
