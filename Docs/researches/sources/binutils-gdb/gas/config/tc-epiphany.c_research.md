# Research: sources/binutils-gdb/gas/config/tc-epiphany.c

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-epiphany.c`
- Purpose: CGEN-based assembler backend for Adapteva Epiphany with custom alignment, operand fixups, relaxation, and push/pop macro expansion.
- Important symbols/config: `force_code_align`, `pic_code`, `epiphany_flags`, `GOT_symbol`, `epiphany_insn`, `md_relax_table`, and pseudo-ops overriding `.text`, `.sect`, `.word`, `.cpu`, `.thumb_func`, `.code`.
- Dependencies/integration: built on CGEN (`epiphany_cgen_cpu_open`, `gas_cgen_finish_insn`, `gas_cgen_record_fixup`), ELF Epiphany headers, GAS relax/fixup APIs, and dwarf2 emission. `md_begin` selects little-endian `bfd_mach_epiphany32`.
- Core behavior: `md_assemble` special-cases `push {..}` / `pop {..}` into generated instruction sequences using `r15` as step size. `epiphany_assemble` runs CGEN assembly and then enforces extra LD/ST constraints not captured by CGEN tables. `epiphany_apply_fix` manually patches compact Epiphany relocation formats. Relaxation upgrades short branches/immediates/load-store displacements to longer encodings in `md_estimate_size_before_relax` and `md_convert_frag`.
- Risks/study notes: manual fixup patching is bit-level and architecture-specific; relax conversion reconstructs instructions by mixing old opcode bits with new addends; push/pop are macro expansions rather than real ISA ops; the long option entry `"mepiphany "` includes a trailing space in the visible source, which looks suspicious.
