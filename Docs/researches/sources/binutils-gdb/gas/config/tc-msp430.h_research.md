# Research: sources/binutils-gdb/gas/config/tc-msp430.h

Source group: `group-000191-0a32bf8a67ed`
Grouped report: `Docs/researches/groups/group-000191-0a32bf8a67ed_research.md`

## `sources/binutils-gdb/gas/config/tc-msp430.h`
Purpose: compile-time target contract for the MSP430 backend.

Important symbols/configuration:
- ELF target basics: `TARGET_FORMAT "elf32-msp430"`, `TARGET_ARCH bfd_arch_msp430`, little-endian `TARGET_BYTES_BIG_ENDIAN 0`.
- `MD_APPLY_FIX3`, `MD_APPLY_SYM_VALUE(FIX) 0`, `TC_HANDLES_FX_DONE`: fixup semantics expected by GAS.
- `MD_PCREL_FROM_SECTION`, `md_relax_frag`, `TC_FORCE_RELOCATION_LOCAL`, `tc_frob_section`, `tc_fix_adjustable`, `md_finish`, `md_allow_local_subtract`: wire generic GAS calls into MSP430-specific implementations.
- `NUMBERS_WITH_SUFFIX 1`: enables hex constants with `h` suffix.
- `RELOC_EXPANSION_POSSIBLE`, `MAX_RELOC_EXPANSION 2`: `tc_gen_reloc()` may emit relocation pairs.
- `TC_FORCE_RELOCATION_SUB_SAME(...)`: keeps relocations for code/debugging symbol differences to preserve linker relaxation correctness.
- `md_allow_eh_opt 0`: disables DWARF CFI optimization due to relocation needs.
- `TC_OBJ_ATTR_v1 1`: advertises object attribute support.

Dependencies:
- Consumed by generic GAS; implemented mostly in `tc-msp430.c`.

Integration role:
- Encodes the policy that MSP430 linker relaxation is more important than aggressive assembler-time constant folding.
- Exposes backend-specific behavior for relocations, symbol subtraction, section frobbing, and finalization.

Risks:
- Several macros intentionally force relocations to remain; changing them can silently break linker relaxation or debug frame correctness.
- Header comments explain semantic constraints that are easy to overlook when modifying fixup behavior.

Study notes:
- This header is dense with policy knobs; it is the quickest summary of why MSP430 behaves differently from simpler GAS ports.
