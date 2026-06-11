# Research: sources/bpf-next/drivers/usb/dwc3/core.c

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/core.c`
- Purpose: main DWC3 core driver implementation for probe/init/teardown, dual-role mode transitions, PHY/clock/reset sequencing, event buffer management, runtime/system PM, and controller revision-specific workarounds.
- Important symbols/config: `dwc3_core_probe`, `dwc3_core_init`, `dwc3_core_exit`, `dwc3_core_remove`, `dwc3_get_dr_mode`, `dwc3_set_prtcap`, `__dwc3_set_mode`, `dwc3_event_buffers_*`, `dwc3_core_soft_reset`, `dwc3_get_properties`; many DT/firmware properties feed quirk bits and thresholds such as `snps,*`, `usb-role-switch`, `usb-psy-name`, `num-hc-interrupters`, `tx-fifo-resize`.
- Dependencies: Linux PM/runtime PM, clock/reset/PHY frameworks, USB PHY and generic PHY APIs, extcon/role-switch, power-supply, xHCI extended capability parsing, plus sibling modules via `dwc3_host_*`, `dwc3_gadget_*`, `dwc3_drd_*`, `dwc3_otg_*`, `dwc3_ulpi_*`, `dwc3_debugfs_*`.
- Integration role: central state machine tying platform/glue drivers to the shared `struct dwc3`; platform drivers mostly prepare resources and call `dwc3_core_probe`, while host/gadget/DRD submodules are entered here based on `dr_mode`, hardware mode, and external role notifications.
- Risks: role switching is concurrency-sensitive (`spin_lock`, `mutex`, workqueue, PM refs); behavior is heavily revision-gated with many silicon-specific branches, so wrong `revision/ip` detection or property configuration can silently misprogram registers; some paths assume PHY arrays exist for port 0; suspend/resume differs by current role and may fail if child drivers or PHY PM ordering diverge.
- Study notes: follow the lifecycle `dwc3_core_probe -> dwc3_core_init -> dwc3_core_init_mode`; then compare unwind paths and PM resume paths, because much of the complexity is symmetric cleanup/re-init rather than steady-state transfer logic.
