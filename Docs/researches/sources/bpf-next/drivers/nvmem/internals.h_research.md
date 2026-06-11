# Research: sources/bpf-next/drivers/nvmem/internals.h

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/internals.h`
Purpose: internal subsystem header defining `struct nvmem_device` and layout helper interfaces.

Important symbols: `struct nvmem_device` stores provider callbacks, sysfs state, layout pointer, keepouts, fixup hook, and ownership/lifetime state. OF-only declarations expose `nvmem_layout_bus_register()`, `nvmem_populate_layout()`, and `nvmem_destroy_layout()` with stubbed no-OF fallbacks.

Dependencies/integration: included by `core.c` and `layouts.c`; not public ABI.

Risks/study notes: this is the authoritative map of which provider fields the core actually tracks. Useful when reading `nvmem_register()` because public `nvmem_config` data is copied into this struct.
