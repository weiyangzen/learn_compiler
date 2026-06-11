# Research: sources/bpf-next/arch/riscv/kernel/cpu.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/cpu.c`
- Purpose: CPU/hart discovery, hartid validation, cached CPU ID registers, and `/proc/cpuinfo` rendering.
- Important symbols: hart lookup helpers, `riscv_get_marchid()`, `riscv_get_mvendorid()`, per-CPU `riscv_cpuinfo`, `cpuinfo_op`, `print_isa()`.
- Dependencies: DT/ACPI CPU enumeration, SBI or M-mode CSR access, ISA feature bitmaps from `cpufeature.c`, CPU hotplug callbacks.
- Integration role: centralizes physical hart mapping and user-visible CPU identity reporting.
- Risks: early DT validation supports both new `riscv,isa-base`/`riscv,isa-extensions` and deprecated `riscv,isa` via fallback flag; mixed firmware formats can fail boot-time validation.
- Study notes: `/proc/cpuinfo` prints both common-denominator `isa` and per-hart `hart isa`; vendor ISA extensions are appended with `print_vendor_isa()`.
