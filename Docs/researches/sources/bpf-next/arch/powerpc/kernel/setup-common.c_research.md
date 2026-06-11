# Research: sources/bpf-next/arch/powerpc/kernel/setup-common.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/setup-common.c`
- Purpose: shared 32/64-bit architecture setup: machine probing, CPU map construction, reboot/poweroff/halt flows, panic notifiers, cache-coherency sanity checks, `/proc/cpuinfo` emission, and major boot orchestration in `setup_arch()`.
- Important symbols: global `ppc_md` machine descriptor; `probe_machine()` selects platform callbacks from linker-collected descriptors; `setup_arch()` sequences DT unflattening, RTAS init, machine probe, CPU maps, MMU setup, interrupt stacks, paging, and mitigation setup; `smp_setup_cpu_maps()` populates possible/present CPU topology; `machine_restart()/power_off()/halt()` are generic control paths.
- Dependencies: device tree, RTAS init, memblock, panic notifier chain, many arch subsystems (`xmon`, MMU, SMP, iommu, KASAN, MCE, KLP, etc.).
- Integration role: this is the main high-level arch bootstrap for PowerPC after very-early setup hands off to generic kernel init.
- Risks: extremely order-sensitive; many later subsystems assume earlier steps have established `ppc_md`, CPU maps, `rtas.dev`, stack/PACA state, and MMU context; some paths differ substantially under `CONFIG_SMP`, `CONFIG_PPC64`, and platform firmware features.
- Study notes: this file is the best top-down map of PowerPC boot sequencing in this subset; use it as the navigation hub when studying `setup_32.c`, `setup_64.c`, RTAS, and mitigation initialization.
