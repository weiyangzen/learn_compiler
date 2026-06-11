# Research: sources/binutils-gdb/sim/rx/load.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/load.c`
- Purpose: RX ELF loader using program headers and preserving special code-section byte ordering semantics.
- Important symbols/config: `rx_big_endian = bfd_big_endian(prog)`; `rx_load`; `xprintf`; `find_section_name_by_offset`; start-PC fallback from reset vector `0xfffffffc` for S-record/zero-entry images; `reset_decoder`.
- Dependencies/integration: uses BFD ELF program-header APIs and `mem_put_blk`; GDB adapter separately builds swap metadata for code sections.
- Risks/study notes: loader comment is critical: code bytes in big-endian mode are already pre-swapped in ELF, so later decoder/disassembler reads must compensate; `highest_addr_loaded` is tracked but not used further in visible code.
