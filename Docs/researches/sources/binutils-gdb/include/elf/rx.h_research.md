# Research: sources/binutils-gdb/include/elf/rx.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/rx.h`
- Purpose: RX ABI header closely parallel to RL78: preliminary/simple relocs, Red Hat extensions, complex expression relocs, CPU/ABI `e_flags`, and relaxation addend encodings.
- Important symbols: `R_RX_RH_RELAX` plus `RX_RELAXA_*` encode linker relaxation metadata; `E_FLAG_RX_*` capture DSP, PID, ABI, string-instruction, and ISA-version properties.
- Risks/study notes: `EF_RX_CPU_RX` visibly overlaps conceptually with later `E_FLAG_RX_*` bits, and the comment notes a collision concern. Like RL78, relocation processing is richer than plain fixups because of embedded expression opcodes.
