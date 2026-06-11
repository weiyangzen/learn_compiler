# Research: sources/bpf-next/arch/loongarch/kernel/cpu-probe.c

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/cpu-probe.c`
- Purpose/keys: CPU feature discovery and reporting, HWCAP population, SIMD width boot override/finalization, address-bit probing, vendor/core naming via IOCSR, ASID/timer/TLB sizing, and `elf_hwcap`/`__ua_limit`/`vm_map_base` setup.
- Deps/role: central architecture capability initialization feeding MMU, ELF auxv, VDSO, uaccess, perf, FPU, LBT, and topology code.
- Risks/notes: mixes CPUCFG, CSR, and IOCSR data sources; feature gating affects userspace-visible HWCAPs. `simd` boot param can mask LSX/LASX even when hardware has them, so study boot policy interactions if vector behavior is surprising.
