# Research: sources/bpf-next/lib/kobject_uevent.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kobject_uevent.c`
- Purpose: construct and deliver kobject uevents to userspace via netlink and optionally a usermode helper.
- Important symbols/config: `kobject_uevent_env`, `kobject_uevent`, `kobject_synth_uevent`, `add_uevent_var`; `CONFIG_NET` enables per-netns netlink sockets and broadcasting; `CONFIG_UEVENT_HELPER` adds helper path/sysctl execution.
- Dependencies: kobject/kset metadata, netlink/socket/skbuff layers, namespaces, UUID parsing, usermode helper infrastructure.
- Integration role: bridge from kernel object lifecycle events (`add/remove/change/move/...`) to userspace hotplug/device managers.
- Risks: environment buffer is bounded (`UEVENT_BUFFER_SIZE` via `struct kobj_uevent_env`), so large env payloads fail. Delivery semantics vary by namespace tagging and helper configuration. `KOBJ_UNBIND` strips `MODALIAS`.
- Study notes: synthetic uevents parse an action string plus UUID/`KEY=VALUE` args; broadcast path distinguishes untagged global delivery from tagged netns-local delivery.
