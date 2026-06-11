# Research: sources/bpf-next/include/linux/greybus/svc.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/svc.h`
- Purpose: Greybus SVC (switch/control service) object and command API.
- Important symbols/config: SVC CPort flag bits, state enum, watchdog-bite enum, `struct gb_svc` storing host/connection/state/device-ID allocator/workqueue/protocol version/watchdog/debugfs/power-monitor rail data. APIs cover lifecycle, route/connection management, interface power/clock/unipro control, activation/resume, DME peer get/set, power-mode programming, ping, and watchdog control.
- Dependencies/integration: SVC is host-device scoped and underpins interface/module orchestration for Greybus fabrics.
- Risks: these commands are management-plane operations with strong ordering implications; some responses write output parameters rather than returning rich structs.
- Study notes: presence of power-monitor debugfs support and watchdog controls shows SVC is more than pure transport setup.
