# Research: sources/binutils-gdb/gas/config/tc-lm32.c

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-lm32.c`
- Purpose: CGEN-based assembler backend for Lattice Mico32, with lightweight option parsing for optional ISA features and standard relocation/fixup hooks.
- Important symbols/configuration: `lm32_insn` is the per-instruction CGEN buffer; `config` bitmask tracks optional features such as multiply/divide/barrel-shift/sign-extend/user/icache/dcache/break, toggled by `-m...-enabled` options.
- Key functions:
  - `md_begin` initializes CGEN and sets arch/mach to LM32.
  - `md_number_to_chars` and `md_atof` honor runtime `target_big_endian`.
  - `md_assemble` delegates encoding to CGEN.
  - `md_cgen_lookup_reloc` maps LM32 operands to GOT/GOTOFF/GPREL/HI16/LO16/branch/call reloc types.
  - `md_pcrel_from_section` avoids resolving undefined/out-of-section/external symbols.
  - `lm32_fix_adjustable` blocks adjustment of VTABLE relocs.
  - `md_apply_fix` zeroes weak-symbol values before deferring to CGEN generic fix logic.
- Dependencies: GAS core, CGEN-generated LM32 desc/opc headers, ELF LM32 reloc definitions, BFD APIs.
- Integration role: mostly a thin CGEN shell with explicit relocation mapping and a few symbol-resolution policies.
- Risks: several unsupported paths abort (`md_pcrel_from`, relaxation hooks); the `config` feature bitmask is parsed here but no visible code in this file enforces instruction availability, so gating likely occurs elsewhere or not at all in this subset.
- Study notes: the backend’s interesting parts are relocation mapping and weak-symbol fixup behavior; most instruction semantics are outsourced to CGEN.
