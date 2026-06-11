# Research: sources/bpf-next/drivers/xen/xenbus/xenbus_probe_frontend.c

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xenbus/xenbus_probe_frontend.c`
- Purpose: frontend-half Xenbus bus definition and enumeration logic for paths under `device/...`, plus boot-time waiting and reconnect/reset behavior.
- Important symbols: `frontend_bus_id`, `xenbus_frontend` bus descriptor, `fe_watch`, `__xenbus_register_frontend`, wait helpers `wait_for_devices`, reset helpers `xenbus_reset_state/front_end`.
- Dependencies: Xenbus core, Xen platform PCI/callback environment, PM hooks, Xenstore notifier registration.
- Integration role: defines the `"xen"` bus, probes frontend PV devices, watches `device` subtree, and optionally waits during boot until essential/non-essential frontend devices finish connecting.
- Special handling: ignores `console/0`, supports delayed restore when xenstored is local, and on HVM can force frontend/backend state resets for reconnect after kexec/kdump-like situations.
- Risks: boot wait logic can stall for up to 5 minutes total; readiness depends on driver `is_ready` and `not_essential` callbacks; reset code writes Xenstore state transitions directly and relies on backend cooperation.
- Study notes: if analyzing guest boot behavior or device reconnect semantics, this is the key frontend orchestration file.
