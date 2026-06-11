# Research: sources/bpf-next/include/linux/extcon-provider.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/extcon-provider.h`
Provider-side API for the extcon framework. Under `CONFIG_EXTCON` it exposes register/unregister, devm variants, allocator/free helpers, sync, state setters, property setters, and property-capability registration; without it, allocators return error pointers and most setters are benign stubs. Dependencies are the consumer-side `linux/extcon.h` definitions and device core. Integration is how producer drivers create and update external-connector state. Risk is config/stub mismatch: provider code can compile without extcon but lose real functionality silently unless return values are checked.
