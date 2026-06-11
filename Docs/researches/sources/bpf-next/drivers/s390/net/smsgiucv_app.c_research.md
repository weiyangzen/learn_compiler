# Research: sources/bpf-next/drivers/s390/net/smsgiucv_app.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/smsgiucv_app.c`
- Purpose: registers for `APP`-prefixed SMSGs and re-emits them to user space as uevents carrying sender, prefix, and message text.
- Important symbols/configuration: `SMSG_PREFIX`, optional `sender` module parameter filter, `struct smsg_app_event`, queued work item `smsg_event_work`, and `smsg_app_callback()`.
- Dependencies: depends on `smsgiucv` callback API, IUCV bus device allocation, workqueues, and VM-only execution via `machine_is_vm()`.
- Integration role: adapter layer from low-level special-message delivery to hotplug-style userspace notification.
- Risks: queued events allocate both list nodes and concatenated env buffers in atomic context; sender filtering is strict string equality after uppercasing module parameter; long SMSGs directly enlarge `SMSG_TEXT=` payload.
- Study notes: callback remains atomic-safe by only queueing work; actual `kobject_uevent_env()` emission is deferred to process context.
