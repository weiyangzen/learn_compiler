# Research: sources/bpf-next/drivers/greybus/module.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/module.c`
- Purpose: represents a Greybus module as a parent device that owns one or more interfaces and exposes a sysfs eject control.
- Important symbols/config: sysfs attrs `eject`, `module_id`, `num_interfaces`; `gb_module_create()`, `gb_module_add()`, `gb_module_del()`, `gb_module_put()`.
- Dependencies: interface create/add/enable/disable/deactivate/del/put, `gb_svc_intf_eject()`, Greybus bus/device core, tracepoints.
- Integration role: SVC hotplug events create/remove these objects; modules group interface lifecycle under a single host-visible parent.
- Risks: interface IDs are derived as `module_id + i`, so correctness depends on SVC event semantics matching that layout; sysfs eject tears down local interfaces before issuing SVC eject, so a later SVC failure leaves the module already locally disabled.
- Study notes: failed interface activation still allows `gb_interface_add()` for non-dummy cases, so a broken interface can still appear in sysfs even if not enabled.
