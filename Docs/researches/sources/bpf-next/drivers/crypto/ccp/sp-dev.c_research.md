# Research: sources/bpf-next/drivers/crypto/ccp/sp-dev.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sp-dev.c`
- Purpose: top-level secure processor core that tracks all SP instances, dispatches shared IRQs, and coordinates CCP/PSP subdevice init/destroy/suspend/resume.
- Important symbols: global `sp_units` list with `sp_unit_lock`; shared IRQ wrapper `sp_irq_handler()`; `sp_request_{ccp,psp}_irq()` and matching frees; `sp_init()`/`sp_destroy()`; `sp_get_psp_master_device()`; module init/exit path dispatching PCI or platform drivers.
- Dependencies/integration: sits above CCP and PSP subdrivers and relies on bus-specific code to populate `sp_device` fields and master-device callbacks.
- Risks: `sp_get_psp_master_device()` takes a write lock while only reading list state, which is unusual but intentional here; shared-IRQ registration/free logic depends on both subdevices clearing handler pointers correctly.
- Study notes: this file is the framework glue. It is small but necessary for understanding why PSP/CCP can share one PCI function and sometimes one IRQ.
