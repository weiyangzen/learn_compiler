# Research: sources/bpf-next/drivers/usb/chipidea/otg.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/otg.h`
- Purpose: OTG helper declarations plus a small workqueue enqueue helper.
- Important symbols: `hw_read_otgsc()`, `hw_write_otgsc()`, `ci_hdrc_otg_init()/destroy()`, `ci_otg_role()`, `ci_handle_vbus_change()`, `ci_handle_id_switch()`, `ci_otg_queue_work()`.
- Dependencies/integration: included by core, debug, and OTG FSM code.
- Risks/study notes: `ci_otg_queue_work()` disables IRQ before queueing and re-enables only if `queue_work()` returns false, so the workqueue/IRQ pairing is central to event serialization.
