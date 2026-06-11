# Research: sources/binutils-gdb/gdb/riscv-none-tdep.c

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/riscv-none-tdep.c`
- Purpose: bare-metal / `GDB_OSABI_NONE` RISC-V target support, mainly for regset/corefile handling outside Linux/FreeBSD.
- Important symbols/configuration: `riscv_gregmap` and `riscv_fregmap` mirror Linux-style corefile layout; `riscv_csrset` is mutable because CSR presence is driven by the current target description; `riscv_update_csrmap` rebuilds the CSR regmap dynamically from the `csr` feature’s register list; `riscv_iterate_over_regset_sections` emits `.reg`, optional `.reg2`, and optional `.reg-riscv-csr`.
- Dependencies: uses target descriptions (`gdbarch_target_desc`, `tdesc_find_feature`, `riscv_feature_name_csr`), user-register name lookup, regcache/regset utilities, and optional `elf_none_init_abi` behind `HAVE_ELF`.
- Integration role: provides a generic non-OS RISC-V ABI registration so bare-metal core dumps or targets with XML descriptions can preserve GPR/FPR/CSR state.
- Risks/study notes: CSR corefile layout is target-description-dependent, and the comment explicitly says the user must read the core with the same target description used to write it. `riscv_csrset.regmap` is global mutable state; repeated updates delete and recreate the map, so shared/global lifetime assumptions matter.
