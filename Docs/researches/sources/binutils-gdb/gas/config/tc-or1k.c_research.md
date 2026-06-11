# Research: sources/binutils-gdb/gas/config/tc-or1k.c

Source group: `group-000193-564b60ec9b9a`
Grouped report: `Docs/researches/groups/group-000193-564b60ec9b9a_research.md`

## `sources/binutils-gdb/gas/config/tc-or1k.c`
Purpose: GAS backend for OpenRISC/OR1K built mostly on CGEN. It delegates instruction parsing/encoding to CGEN, provides pseudo-ops, relocation mapping, ELF flag finalization, and DWARF CFI defaults.

Important symbols/configuration:
- `or1k_insn`: wrapper for CGEN instruction state, fixups, and encoded buffer.
- `md_begin`: opens CGEN CPU descriptor with big-endian configuration and installs operand parser callback.
- `md_assemble`: calls `or1k_cgen_assemble_insn` and `gas_cgen_finish_insn`.
- `md_cgen_lookup_reloc`: currently only special-cases `OR1K_OPERAND_DISP26` to `BFD_RELOC_OR1K_REL_26`.
- `or1k_apply_fix`: delegates to `gas_cgen_md_apply_fix`, then marks TLS-related symbols thread-local.
- `.nodelay` pseudo-op sets `EF_OR1K_NODELAY` in `or1k_elf_final_processing`.

Dependencies:
- CGEN infrastructure: `cgen.h`, `opcodes/or1k-desc.h`, `opcodes/or1k-opc.h`, and `gas_cgen_*` helpers.
- ELF OR1K ABI definitions from `elf/or1k.h`.
- DWARF CFI support via `dw2gencfi.h`.

Integration role:
- This file is a thin architecture adapter between GAS generic logic and CGEN-generated assembler tables/encoders.
- It also provides target relocation serialization via `tc_gen_reloc` and section-relative pcrel origin calculation via `md_pcrel_from_section`.

Risks:
- `md_parse_option` is effectively stubbed; `-m` is declared but ignored, so machine selection/config growth is unfinished here.
- `md_convert_frag` is `/* FIXME */`; any future OR1K relaxable frags would need real implementation.
- `last_insn_had_delay_slot` is tracked but unused beyond assignment; delay-slot policy is not enforced in this file.
- Relocation lookup only handles an explicit operand case; additional operand types rely on CGEN-provided metadata/fixup state being correct.

Study notes:
- Compared with ns32k/pdp11, this backend is intentionally minimal because CGEN owns most syntax and encoding logic.
- The most target-specific code here is relocation post-processing and ELF/CFI metadata.
