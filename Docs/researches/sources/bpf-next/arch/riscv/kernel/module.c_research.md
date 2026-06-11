# Research: sources/bpf-next/arch/riscv/kernel/module.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/module.c`
- Purpose: applies RISC-V ELF relocations to kernel modules, supports relocation accumulation cases, optional PLT/GOT generation, and final alternatives patching.
- Important symbols: many `apply_r_riscv_*_rela()` handlers, `reloc_handlers[]`, `apply_relocate_add()`, `module_finalize()`.
- Dependencies: ELF relocation semantics, optional `CONFIG_MODULE_SECTIONS`, hash table/list helpers, module alternatives.
- Integration role: core architecture-specific module linker/relocator.
- Risks: this is another correctness-critical file. PC-relative HI20/LO12 pairing logic scans relocation sections to find the matching HI20 entry; wrong pairing breaks codegen. TLS and dynamic-linking relocations are explicitly unsupported and fail.
- Study notes: ADD/SUB/SET/ULEB128 relocations may be accumulated per target location in a temporary hash table so overflow can be checked before final store.
