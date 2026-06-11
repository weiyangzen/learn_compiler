# Research: sources/bpf-next/arch/x86/kernel/machine_kexec_32.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/machine_kexec_32.c`
- Purpose: 32-bit machine-dependent kexec transition support, including temporary page tables and final relocation jump.
- Key symbols/config: `machine_kexec_prepare()`, `machine_kexec_cleanup()`, `machine_kexec()`, page-table alloc/free helpers, `machine_kexec_prepare_page_tables()`, and low-level `load_segments()`.
- Dependencies/integration: relies on control-code page, relocation stub `relocate_kernel`, ftrace save/restore, page attribute changes (`set_memory_x/nx`), and optional context preservation for `CONFIG_KEXEC_JUMP`.
- Risks/study notes: once `machine_kexec()` starts, no allocation/failure is allowed; IDT/GDT are invalidated before transfer; only minimal mappings are created for control page virtual/physical execution.
