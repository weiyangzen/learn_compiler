# Research: sources/bpf-next/drivers/greybus/svc.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/svc.c`
- Purpose: implements the SVC protocol endpoint, including protocol handshake, hotplug event handling, power/DME/route/connection wrapper ops, sysfs/debugfs, and deferred request processing.
- Important symbols/config: SVC state machine (`GB_SVC_STATE_RESET`, `PROTOCOL_VERSION`, `SVC_HELLO`); sysfs attrs `endo_id`, `ap_intf_id`, `intf_eject`, `watchdog`, `watchdog_action`; deferred request wrapper `struct gb_svc_deferred_request`; `gb_svc_create()/add()/del()`.
- Dependencies: operation helpers, static SVC connection creation, module/interface lifecycle helpers, debugfs root, watchdog support, pwrmon protocol messages.
- Integration role: control-plane heart of a Greybus host. It discovers the AP/Endo link, creates modules/interfaces on hotplug events, and exposes low-level control services used by `interface.c`.
- Risks: several paths are explicitly marked hacks/FIXME, especially forced eject and the post-HELLO UniPro power-mode change; device registration happens only after receiving `SVC_HELLO`, so SVC exists in a partially initialized state before that; deferred processing relies on manual operation refcounting to outlive request handlers.
- Study notes: request ordering is enforced strictly by `svc->state`; hotplug and mailbox/oops requests are quickly validated then deferred onto an ordered workqueue to serialize topology changes outside the request path.
