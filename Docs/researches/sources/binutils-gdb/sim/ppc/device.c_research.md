# Research: sources/binutils-gdb/sim/ppc/device.c

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/device.c`
Core implementation of the simulator’s Open Firmware-style device tree, instances, properties, interrupt edges, handle mapping, event integration, and lifecycle/init plumbing. Key internals are `_device`, `_device_instance`, property/interrupt linked lists, `device_create[_from]`, instance creation/deletion, typed property add/find/set helpers, interrupt attach/detach/dispatch, IO/DMA/address callback trampolines, external phandle/ihandle conversion via `cap`, and init phases (`device_clean`, `device_init_*`). It integrates almost everything else: `device_table`, `psim`, `events`, `cap`, tree/property consumers, and child device callbacks. Risks/study notes: multiple functions use `vsprintf`, `strcpy`, `strcat`, and fixed buffers with post-hoc overflow checks; property/interrupt lookups are linear lists; “temporary” is misspelled as `tempoary_object` in logic and types, so readers should track that exact identifier.
