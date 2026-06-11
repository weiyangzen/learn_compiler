# Research: sources/binutils-gdb/gas/config/tc-mips.h

Source group: `group-000190-1ff4957f0655`
Grouped report: `Docs/researches/groups/group-000190-1ff4957f0655_research.md`

## `sources/binutils-gdb/gas/config/tc-mips.h`
- Purpose: target hook header that wires GAS’s generic assembler pipeline to the MIPS backend in `tc-mips.c`; it is mostly policy/configuration plus declarations for MIPS-specific lifecycle, relocation, DWARF, and symbol handling.
- Important configuration: defaults to big-endian unless overridden; sets `TARGET_ARCH` to `bfd_arch_mips`; enables reloc expansion (`RELOC_EXPANSION_POSSIBLE`, `MAX_RELOC_EXPANSION 3`), local numeric labels, working `.word`, repeatable cons expressions, and target-sized addresses via `TC_ADDRESS_BYTES`.
- Important symbols/hooks: `mips_relax_frag`, `mips_target_format`, `mips_after_parse_args`, `mips_define_label`, `mips_frob_file*`, `mips_fix_adjustable`, `mips_force_relocation*`, `mips_elf_final_processing`, `mips_md_finish`, `mips_emit_delays`, `mips_cfi_frame_initial_instructions`, `tc_mips_regname_to_dw2regnum`, and object-attribute conversion via `mips_convert_symbolic_attribute`.
- Dependencies/integration: tied to BFD architecture/flavor decisions, ELF/ECOFF/IRIX conditionals, DWARF2 CFI generation, and GAS fragment/fixup hooks. `struct mips_segment_info` and `TC_SYMFIELD_TYPE` extend GAS per-segment/per-symbol storage.
- Risks: a large amount of behavior is hidden behind macros and conditional compilation, so object-format differences matter a lot; relocation forcing is intentionally conservative for ELF shared-library support; PIC mode, compact EH, and IRIX-specific branches can easily diverge from non-ELF paths.
- Study notes: treat this file as the contract surface for the MIPS port. To understand actual behavior, follow the declared functions in `tc-mips.c`, especially fixup forcing, file-finalization hooks, delay-slot flushing, and DWARF/CFI relocation rules.
