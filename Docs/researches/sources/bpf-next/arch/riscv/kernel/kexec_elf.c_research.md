# Research: sources/bpf-next/arch/riscv/kernel/kexec_elf.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/kexec_elf.c`
- Purpose: kexec_file loader for ELF-format kernels.
- Important symbols: `riscv_kexec_elf_load()`, `elf_find_pbase()`, `elf_kexec_load()`, `elf_kexec_ops`.
- Dependencies: generic ELF parsing, `arch_kexec_locate_mem_hole()`, `kexec_add_buffer()`, `load_extra_segments()`.
- Integration role: chooses placement for ELF load segments, copies them into the image, then adds initrd/cmdline/FDT extras.
- Risks: assumes lowest physical and virtual addresses can define a consistent relocation base; alignment is hardcoded to `PMD_SIZE` for current boot protocol.
- Study notes: `image->start` becomes entry virtual offset rebased onto the chosen physical base.
