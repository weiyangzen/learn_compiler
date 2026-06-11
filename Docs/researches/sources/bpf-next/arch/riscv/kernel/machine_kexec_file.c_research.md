# Research: sources/bpf-next/arch/riscv/kernel/machine_kexec_file.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/machine_kexec_file.c`
- Purpose: shared helpers for kexec_file loaders, crash dump ELF header generation, purgatory relocations, and extra segment loading.
- Important symbols: `kexec_file_loaders[]`, `arch_kexec_apply_relocations_add()`, `load_extra_segments()`, crash-only `prepare_elf_headers()` and `setup_kdump_cmdline()`.
- Dependencies: ELF relocation types, purgatory symbol patching, device-tree setup, crash memory walkers, generic kexec buffer allocation.
- Integration role: common backend used by both ELF and raw Image file loaders.
- Risks: relocation application is architecture-specific and incomplete by design; unsupported relocation types fail the load. Immediate encoding macros must exactly match RISC-V relocation semantics.
- Study notes: for crash kernels, it prepends `elfcorehdr=<addr>` to the command line and excludes the crashkernel range from generated ELF headers.
