# Research: sources/bpf-next/drivers/macintosh/windfarm_core.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_core.c`
- Purpose: core registry and scheduler for Windfarm. It owns global sensor/control lists, a `platform_device` named `"windfarm"`, a 1 Hz kernel thread, and a blocking notifier chain used by machine-specific control-loop clients.
- Key symbols: `wf_register_control()`, `wf_register_sensor()`, `wf_register_client()`, `wf_set_overtemp()/wf_clear_overtemp()`, `wf_thread_func()`, `wf_notify()`. Sysfs attributes are attached directly to `wf_platform_device.dev`.
- Dependencies/integration: all other Windfarm modules depend on this API shape from `windfarm.h`; clients receive `WF_EVENT_NEW_*`, `WF_EVENT_TICK`, and overtemp events.
- Risks: unregister paths do not call `device_remove_file()`, so sysfs lifetime is tied to kref/free with no explicit removal visible here. Notifications are emitted while `wf_lock` is held, which makes callback reentrancy/lifetime coupling important. There is no removal event for clients.
