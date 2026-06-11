# Research: sources/binutils-gdb/gas/config/tc-msp430.c

Source group: `group-000191-0a32bf8a67ed`
Grouped report: `Docs/researches/groups/group-000191-0a32bf8a67ed_research.md`

## `sources/binutils-gdb/gas/config/tc-msp430.c`
Purpose: full MSP430/MSP430X/MSP430Xv2 GAS backend. It handles option parsing, ISA/microcontroller selection, operand parsing, instruction encoding, polymorphic branch expansion, relaxation, fixup/reloc generation, ABI attribute validation/emission, profiler pseudo-op support, and target-specific hazards/errata handling.

Important symbols/configuration:
- ISA selection: `selected_isa`, `target_is_430x()`, `target_is_430xv2()`.
- Global mode flags: `msp430_enable_relax`, `msp430_enable_polys`, `large_model`, interrupt-NOP controls, data-region controls, silicon errata bitfields.
- Opcode lookup: `msp430_hash` populated from `msp430_opcodes` in `md_begin()`.
- Operand parsers: `msp430_srcoperand()` and `msp430_dstoperand()` implement MSP430 addressing modes, immediate-part extractors (`#lo/#hi/#llo/#lhi/#hlo/#hhi`), constant-generator folding, 20-bit checks, and symbolic/PC-relative handling.
- Core encoder: `msp430_operands()` handles all instruction formats, extended instructions, synthetic instructions like `BRA`/`MOVA`/`RETA`, repeat instructions, branch relaxable forms, and emits `fix_new_exp()` relocations.
- Relaxation machinery: `md_relax_table`, `md_estimate_size_before_relax()`, `md_convert_frag()`, `msp430_relax_frag()`.
- ABI/object attributes: `msp430_object_attribute()` validates `.mspabi_attribute` and `.gnu_attribute`; `msp430_md_finish()` emits final ELF attributes.
- Section/runtime hooks: `msp430_make_init_symbols()`, `msp430_section()`, `msp430_frob_section()`, `.comm/.lcomm` wrappers force crt0 helper symbol references.
- Profiling support: `.profiler` pseudo-op writes structured records into `.profiler`.
- Fixups/relocs: `md_apply_fix()`, `tc_gen_reloc()`, `msp430_force_relocation_local()`, `msp430_fix_adjustable()`, `msp430_allow_local_subtract()`, `msp430_insert_uleb128_fixes()`.

Dependencies:
- GAS core: frags, fixups, pseudo-op parsing, symbol/section APIs, DWARF hooks.
- MSP430 opcode and ELF attribute/reloc definitions from `opcode/msp430.h` and `elf/msp430.h`.
- BFD ELF attribute APIs such as `bfd_elf_add_proc_attr_int` / `bfd_elf_add_obj_attr_int`.
- `libiberty` helpers like `startswith`, `ARRAY_SIZE`, `xmemdup`.

Integration role:
- This is the authoritative assembler implementation for MSP430-family ELF output.
- It sits at the boundary between front-end assembly syntax and linker-visible relocation/relaxation semantics.
- It also coordinates with MSP430 runtime/linker conventions by synthesizing references like `__crt0_init_bss`, `__crt0_movedata`, and array-runner symbols.

Risks:
- Statefulness is high: interrupt hazard tracking, repeat counts, relaxation state, and errata logic all rely on static mutable state inside `msp430_operands()`.
- Relaxation intentionally changes branch sizes and blocks some symbol-difference folding; subtle linker/assembler interactions are central here.
- Interrupt NOP insertion/warnings are architecture- and option-sensitive; wrong defaults or future opcode additions can create silent hazard gaps.
- Operand parsing mutates strings in place (`*h = 0` for indexed mode), so callers must supply writable buffers.
- Huge MCU table drives `-mmcu`; maintenance must stay in sync with GCC per the file comment.
- Many relocation cases are MSP430X-specific and encode upper 4 bits into extension words; easy place for regressions.

Study notes:
- Read `msp430_srcoperand()` first; most later encoding logic assumes its `reg/am/ol/mode/vshift/expp` contract.
- `try_encode_mova()` is a focused sub-encoder for 20-bit address move aliases and a good entry point for MSP430X-specific syntax.
- The relaxation pipeline for polymorphic branches is split across opcode tables (`msp430_rcodes`/`hcodes`), `frag_variant`, `md_estimate_size_before_relax()`, and `md_convert_frag()`.
- `msp430_md_finish()` is important: backend work continues after parsing ends, especially uleb128 relocs and attribute emission.
