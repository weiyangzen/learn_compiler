# Research: sources/bpf-next/include/linux/firmware/xlnx-event-manager.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/xlnx-event-manager.h`
- Purpose: registration API for Xilinx/AMD event-manager callbacks layered on ZynqMP firmware services.
- Important symbols: `event_cb_func_t`, `xlnx_register_event()`, `xlnx_unregister_event()`, payload constant `CB_MAX_PAYLOAD_SIZE`, event/node IDs like `EVENT_SUBSYSTEM_RESTART`, `PM_DEV_ACPU_0`.
- Dependencies/config: depends on `xlnx-zynqmp.h` enums such as `enum pm_api_cb_id`; gated by `CONFIG_XLNX_EVENT_MANAGER` with `-ENODEV` stubs when unreachable.
- Integration role: decouples event consumers from low-level PM notifier registration/dispatch.
- Risks: callback signature exposes raw `u32` payload words with no type safety; disabled-config stubs require callers to degrade gracefully.
- Study notes: look at this together with `zynqmp_pm_register_notifier()` in the base firmware header.
