# Research: sources/bpf-next/arch/s390/kernel/kexec_elf.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/kexec_elf.c`
Purpose: ELF-format loader for `kexec_file_load` on s390.

Important symbols/configuration: `kexec_file_add_kernel_elf()` walks `PT_LOAD` program headers, places segments at `p_paddr`-based destinations, tracks total memory in `s390_load_data`, records the kernel entry segment, and adds IPL report components with signed/verified flags; `s390_elf_probe()` checks only ELF magic; ops table `s390_kexec_elf_ops`.

Dependencies: `Elf_Ehdr`/`Elf_Phdr`, `kexec_add_buffer`, crashkernel offseting, `STARTUP_KDUMP_OFFSET`, `PARMAREA`, `ipl_report_add_component`, optional signature verify hook.

Integration role: one of the loader backends listed by `machine_kexec_file.c`; defers shared initrd/purgatory/report assembly to `kexec_file_add_components()`.

Risks: entry-point mapping depends on `entry - phdr->p_paddr < phdr->p_memsz`; malformed but magic-correct ELF is only rejected in `load`, not `probe`, by design to keep other loaders from mis-consuming the image.

Study notes: contrast with `kexec_image.c`: this one interprets segment layout, while the raw-image loader just copies a blob.
