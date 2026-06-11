# Research: sources/binutils-gdb/bfd/cpu-riscv.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-riscv.c`
Purpose: RISC-V arch metadata, relaxed scan logic for `rv32/rv64` extension strings, spec-version tables, and mapping-symbol recognition. Important symbols: `riscv_compatible`, `riscv_scan`, `bfd_riscv_arch`, `arch_info_struct[]`, `riscv_isa_specs[]`, `riscv_priv_specs[]`, `riscv_get_priv_spec_class_from_numbers`, and `riscv_elf_is_mapping_symbols`. Dependencies/integration: includes `cpu-riscv.h`; real machine compatibility is deferred to `_bfd_riscv_elf_merge_private_bfd_data`, while this file handles name/spec classification. Risks/study notes: the default arch is `riscv` with machine `0` but 64-bit widths, and scan intentionally ignores trailing extension text only for non-default entries.
