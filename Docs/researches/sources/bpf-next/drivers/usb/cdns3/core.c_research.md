# Research: sources/bpf-next/drivers/usb/cdns3/core.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/cdns3/core.c`
- Purpose: top-level CDNS3/CDNSP DRD orchestration for role initialization, role switching, wakeup IRQ handling, runtime/system power transitions, and core probe/remove helpers.
- Important symbols: `cdns_role_start()`, `cdns_role_stop()`, `cdns_core_init_role()`, `cdns_hw_role_state_machine()`, `cdns_hw_role_switch()`, `cdns_role_set()/get()`, `cdns_wakeup_irq()`, `cdns_init()/remove()`, `cdns_suspend()/resume()`.
- Dependencies/integration: consumes `struct cdns` from `core.h`; delegates OTG/strap/version logic to `drd.c`, host role registration to `cdns_host_init()`, gadget role registration through `cdns->gadget_init`, and integrates Linux USB role-switch plus PM-runtime APIs.
- Risks/study notes: role transitions are split across mutex-protected state mutation and external start/stop callbacks, so sequencing matters. `cdns_remove()` unconditionally unregisters `role_sw`, unlike the guarded failure path in `cdns_init()`, so correctness depends on unregister tolerating null/uninitialized handles.
