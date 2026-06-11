# Research: sources/binutils-gdb/include/elf/visium.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/visium.h`
- Purpose: Visium ABI header with simple absolute/PC-relative/high-low/immediate relocations and architecture bits in `e_flags`.
- Important config: `EF_VISIUM_ARCH_*` is a bitset rather than a single enumerated machine selector.
- Risks/study notes: GNU vtable relocs live at high numbers (`200+`), leaving a sparse namespace. Architecture flags appear combinable, so link compatibility checks should mask bits, not compare one constant.
