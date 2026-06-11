# Research: sources/binutils-gdb/gas/config/tc-m32r.c

Source group: `group-000186-9f7ff4a9cef5`
Grouped report: `Docs/researches/groups/group-000186-9f7ff4a9cef5_research.md`

## `sources/binutils-gdb/gas/config/tc-m32r.c`
- GAS backend for Renesas M32R/M32RX/M32R2. It handles option parsing, CGEN-based assembly, alignment, automatic and explicit parallel issue, PIC/GOT/PLT relocation handling, relaxation, and ELF flag emission.
- Core state includes `prev_insn`, `seen_relaxable_p`, `pic_code`, `m32r_relax`, `enable_m32rx`, `enable_special`, `enable_special_m32r`, `enable_special_float`, warning toggles, `use_parallel`, `optimize`, `m32r_flags`, and the unmatched HI-reloc list `m32r_hi_fixup_list`.
- `md_parse_option` supports architecture selection, endianness, parallel scheduling controls, hidden/bitinst/float instruction enables, unmatched-high warnings, `-KPIC`, and `-O` optimization. `allow_m32rx` updates both BFD architecture and the CGEN machine mask.
- `md_begin` initializes CGEN, operand-instance tables, a local `.sbss` section for `.scomm`, and a fake `.scommon` section/symbol. That makes this file responsible for both instruction encoding and some target-specific section model behavior.
- Assembly path is sophisticated. `assemble_two_insns` handles explicit `||` and `->`; `md_assemble` also tries to auto-pack adjacent 16-bit instructions into parallel pairs when hazards and relaxation rules permit. Hazard checks are implemented by `first_writes_to_seconds_operands`, `writes_to_pc`, and `can_make_parallel`.
- Alignment is semantic, not cosmetic: `fill_insn`, `m32r_handle_align`, and `m32r_fill_insn` enforce 32-bit boundaries for 32-bit instructions and resolve pending debug symbols without forcing premature NOPs.
- Relaxation supports short-to-long branch expansion with alignment-sensitive growth. `md_relax_table`, `m32r_relax_frag`, `md_estimate_size_before_relax`, and `md_convert_frag` emit either encoded displacements or linker-visible fixups for unresolved/external targets.
- PIC/reloc handling is extensive. `m32r_parse_name` parses `@GOT`, `@GOTOFF`, and `@PLT`; `m32r_check_fixup` and `m32r_cgen_record_fixup_exp` translate expression forms into reloc types; `m32r_frob_file` reorders unmatched HI16 relocs so they immediately precede matching LO16 relocs.
- Dependencies: GAS core, CGEN M32R descriptions, ELF M32R relocations, and BFD section/fixup machinery.
- Risks: multiple mutable global modes interact; explicit and implicit parallelization both mutate instruction order/fixup placement; PIC relocation correctness depends on fragile `opinfo` and fixup ordering; and several architecture/special-instruction checks are duplicated across code paths.
- Study notes: understand `prev_insn` and `seen_relaxable_p` first, then the HI16/LO16 matching pipeline, then the explicit/implicit parallel issue paths.
