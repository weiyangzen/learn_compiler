# Research: sources/binutils-gdb/sim/rl78/load.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/load.c`
- Purpose: ELF program loader for RL78 simulator using program headers rather than sections.
- Important symbols/config: `rl78_load`; helper `xprintf`; `find_section_name_by_offset`; MCU mode selection from ELF `e_flags` (`E_FLAG_RL78_G10/G13/G14`); ROM bound tracking via `mem_rom_size`; start-PC fallback for S-records/zero entry.
- Dependencies/integration: uses BFD ELF APIs, `mem_put_blk`, `init_cpu`, and global mode flags from `cpu.c`; called by both GDB and standalone frontends.
- Risks/study notes: loader rejects images entering RAM/SFR space above `0xeffff`; manual CLI mode selection can be overridden by ELF flags unless flags are unrecognized; only loadable file contents are copied, no explicit BSS zero-fill logic is visible here.
