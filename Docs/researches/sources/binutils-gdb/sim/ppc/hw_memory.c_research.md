# Research: sources/binutils-gdb/sim/ppc/hw_memory.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_memory.c`
- Purpose/integration: physical memory descriptor plus allocator implementing Open Firmware-style `claim` and `release` methods over configured memory banks.
- Important symbols/risks/study notes: `hw_memory_init_address` builds the attach map and free-list, `hw_memory_set_available` syncs the `available` property, and instance methods `hw_memory_instance_claim`/`release` manage chunk splitting/merging. Risks: implementation assumes single-cell addresses/sizes, allocation is first-fit with ad hoc alignment normalization, and property/state consistency is critical because other pseudo-devices claim from this allocator.
