# Research: sources/binutils-gdb/sim/common/hw-base.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-base.c`
- Purpose: core device-construction/lifecycle logic for the simulator hardware tree.
- Important symbols: generic unit/address translators (`generic_hw_unit_decode`, `generic_hw_unit_encode`, `generic_hw_unit_address_to_attach_address`, `generic_hw_unit_size_to_attach_size`), default panic/passthrough bus methods, `hw_create`, `hw_finish`, `hw_delete`, and `do_hw_attach_regs`.
- Dependencies/integration: depends on the generated `hw_descriptors` table from `hw-config.h`; coordinates creation/deletion of alloc/property/port/event/handle/instance sub-objects; invokes descriptor-specific `to_finish`.
- Risks/study notes: this is the central object graph constructor, so descriptor registration and subsystem init order matter; `do_hw_attach_regs` walks multiple property names and auto-attaches devices to parent buses; path strings are built recursively and stored on the per-device heap.
