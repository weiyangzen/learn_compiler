# Research: sources/bpf-next/fs/binfmt_elf_fdpic.c

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/binfmt_elf_fdpic.c`
- Purpose: Linux `linux_binfmt` loader for ELF FDPIC binaries plus optional ELF core-dump support; registers via `core_initcall(init_elf_fdpic_binfmt)` and fills `elf_fdpic_format` with `.load_binary` and conditional `.core_dump`.
- Key flow: `load_elf_fdpic_binary()` validates ELF/FDPIC, reads program headers via `elf_fdpic_fetch_phdrs()`, resolves `PT_INTERP`, computes stack policy from `PT_GNU_STACK`, calls `begin_new_exec()`, maps executable/interpreter with `elf_fdpic_map_file()`, builds argv/envp/auxv/loadmaps in `create_elf_fdpic_tables()`, then `start_thread()`. Mapping splits by MMU/NOMMU and arrangement flags (`CONSTDISP`, `CONTIGUOUS`, direct `mmap`).
- Integration/risk notes: tightly coupled to `mm_struct`, arch hooks (`elf_fdpic_arch_lay_out_mm`, `ELF_FDPIC_PLAT_INIT`, `ARCH_DLINFO`), and user-copy helpers; ABI-critical fields include `exec_fdpic_loadmap`/`interp_fdpic_loadmap` and auxv entries. Watch cross-config behavior (`CONFIG_MMU`, `CONFIG_ELF_CORE`), dynamic-section validation in `PT_DYNAMIC`, and error unwinding of interpreter/loadmap allocations.
