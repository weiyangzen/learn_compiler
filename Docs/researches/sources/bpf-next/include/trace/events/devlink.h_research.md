# Research: sources/bpf-next/include/trace/events/devlink.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/devlink.h`
- Purpose: devlink tracepoints for hardware messages/errors, health reports/state transitions, and trap reports; compiled only when `CONFIG_NET_DEVLINK` is enabled.
- Important symbols/configuration: normal tracepoint definitions live under `IS_ENABLED(CONFIG_NET_DEVLINK)`; otherwise the header provides stub inline trace functions for `trace_devlink_hwmsg()` and `trace_devlink_hwerr()`.
- Dependencies: `linux/device.h`, `net/devlink.h`, `linux/tracepoint.h`.
- Integration role: exposes driver- and device-identified telemetry with bus name, device name, driver name, and message-specific payloads. `devlink_hwmsg` uses a dynamic byte array for hardware message contents.
- Risks: ABI differs by config in the sense that tracing disappears behind stubs when devlink is disabled. `devlink_trap_report` accepts `skb` but does not record packet contents, only metadata and interface name.
- Study notes: the conditional stub pattern is important: call sites can always invoke the trace helpers without extra `#ifdef`s.
