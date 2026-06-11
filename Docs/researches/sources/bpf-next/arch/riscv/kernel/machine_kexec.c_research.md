# Research: sources/bpf-next/arch/riscv/kernel/machine_kexec.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/machine_kexec.c`
- Purpose: machine-side kexec preparation, shutdown, crash shutdown, and final transfer to the new kernel.
- Important symbols: `machine_kexec_prepare()`, `machine_shutdown()`, `machine_crash_shutdown()`, `machine_kexec()`.
- Dependencies: FDT validation, relocation stub symbols, SMP stop helpers, icache flush, executable control page setup.
- Integration role: final bridge between loaded `kimage` and actual reboot into the next kernel.
- Risks: non-crash kexec depends on relocation code fitting inside one control page and being made executable; crash path skips relocation and jumps directly.
- Study notes: preparation scans image segments to find the DTB by `fdt_check_header()` and caches its physical address in `image->arch.fdt_addr`.
