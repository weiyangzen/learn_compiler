# Research: sources/bpf-next/drivers/firmware/arm_scmi/notify.c

Source group: `group-001289-2a5b3f2a34fd`
Grouped report: `Docs/researches/groups/group-001289-2a5b3f2a34fd_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/notify.c`
- Purpose: SCMI notification core. It decouples IRQ-time notification receipt from process-context delivery, dynamically manages event handlers, and toggles firmware-side event generation based on active listeners.
- Important symbols/configuration: `struct scmi_notify_instance` is per-SCMI-instance state; `struct scmi_registered_events_desc` is per-protocol event metadata plus queue/worker; `struct scmi_registered_event` is per-event metadata; `struct scmi_event_handler` is the per `(proto, evt, src)` notifier chain. Keys are packed with `MAKE_HASH_KEY()` / `MAKE_ALL_SRCS_KEY()`. Per-protocol queues are `kfifo`-backed work items.
- Dependencies: `notify.h` protocol-facing event contracts, SCMI protocol acquisition/release hooks from the core driver, workqueues, notifier chains, kfifo, hash tables, and memory-order helpers.
- Integration role: protocol modules register event descriptors through `scmi_register_protocol_events()`. IRQ path calls `scmi_notify()`, which enqueues payloads and schedules per-protocol workers. Clients register callbacks via handle `notify_ops`, and the core enables/disables firmware notifications lazily per source.
- Risks: lock/refcount rules are intricate (`pending_mtx` before `registered_mtx`), and correctness depends on that order; handler state can be pending or active, so protocol late-init must reconcile them carefully; queue writes split header/payload across two `kfifo_in()` calls and rely on `in_flight` recovery on the consumer side; event enable refcounting across “all sources” vs specific sources is easy to misuse.
- Study notes: follow these paths: `scmi_notifier_register()` -> handler lookup/create -> optional `scmi_enable_events()`; IRQ path `scmi_notify()` -> `queue_work()`; worker path `scmi_events_dispatcher()` -> header parse -> payload parse -> `blocking_notifier_call_chain()`.
