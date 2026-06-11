# Research: sources/binutils-gdb/gas/config/tc-mt.c

Source group: `group-000191-0a32bf8a67ed`
Grouped report: `Docs/researches/groups/group-000191-0a32bf8a67ed_research.md`

## `sources/binutils-gdb/gas/config/tc-mt.c`
Purpose: GAS backend for Morpho Technologies MT architectures, implemented on top of CGEN-generated instruction descriptions. It mainly selects architecture variants, delegates encoding to CGEN, enforces pipeline/scheduling hazard warnings, and maps operand types to relocations.

Important symbols/configuration:
- Architecture selection: `mt_mach`, `mt_mach_bitmask`, `mt_flags`, `mt_arch`, driven by `-march=...`.
- `no_scheduling_restrictions`: disables hazard diagnostics with `-nosched`.
- `md_begin()`: opens CGEN CPU descriptor with big-endian mode, initializes assembler tables, sets ELF flags and BFD machine, enables `$`-hex literals.
- `md_assemble()`: uses `mt_cgen_assemble_insn()` plus `gas_cgen_finish_insn()`, then applies backend hazard heuristics based on instruction attributes.
- Hazard tracking state: delayed-load register tracking, previous branch/memory/IO/arithmetic flags, conditional-branch checks.
- `md_cgen_lookup_reloc()`: operand-type to reloc mapping for `IMM16O`, `IMM16`, `IMM16Z`, `LOOPSIZE`.
- `mt_apply_fix()` and `mt_fix_adjustable()`: mostly delegate to CGEN/GAS while adjusting PC-relative 32-bit relocations and suppressing adjustment of external/weak symbols.

Dependencies:
- GAS + CGEN stack: `cgen.h`, `mt-desc.h`, `mt-opc.h`, `gas_cgen_*` helpers.
- ELF MT definitions from `elf/mt.h`.
- DWARF line info via `dwarf2_emit_insn`.

Integration role:
- Thin target backend around CGEN-generated instruction semantics.
- Adds architecture flagging and user-facing warnings for pipeline scheduling hazards that CGEN encoding alone would not catch.

Risks:
- Scheduling checks are warning-only and stateful; they do not prevent emission of hazardous instruction streams.
- Hazard logic is architecture-conditional and partially tied to specific operand fields like `f_sr1`, `f_sr2`, `f_dr`, `f_drrr`; new CGEN descriptions must preserve these assumptions.
- `md_estimate_size_before_relax()` is fatal and `md_convert_frag()` empty, so no relaxation path exists.
- `md_assemble()` hardcodes `dwarf2_emit_insn(4)`, consistent with 32-bit fixed-width instructions, so any future variable-length ISA extension would need structural changes.

Study notes:
- This backend is best understood as “CGEN encoding + manual hazard checker”.
- `md_cgen_lookup_reloc()` is the key place where CGEN operand numbering becomes BFD relocation semantics.
