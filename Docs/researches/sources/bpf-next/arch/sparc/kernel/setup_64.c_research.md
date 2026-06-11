# Research: sources/bpf-next/arch/sparc/kernel/setup_64.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/setup_64.c`
- Purpose: SPARC64 early boot, runtime patching, hardware capability derivation, IRQ stack allocation, and initial architecture setup.
- Important symbols: `boot_flags_init()`, `per_cpu_patch()`, `sun4v_patch_*()`, `sun_m7_patch_2insn_range()`, `popc_patch()`, `pause_patch()`, `start_early_boot()`, `sparc64_elf_hwcap`, `init_sparc64_elf_hwcap()`, `alloc_irqstack_bootmem()`, `setup_arch()`.
- Key behavior: patches instruction sequences per CPU/hypervisor family, initializes sun4v hypervisor API support, derives userspace HWCAP bits from chip tables or machine description, reports capabilities, and allocates per-CPU hardirq/softirq stacks after CPU discovery.
- Dependencies/integration: depends on patch-section symbols, `tlb_type`, `sun4v_chip_type`, MDESC access, memblock, early console, and trap/IRQ initialization.
- Risks/study notes: heavy reliance on self-modifying code with explicit `flush`/`wmb`; HWCAP logic mixes firmware-provided `hwcap-list` with hardcoded fallbacks; the `-P` boot switch forcibly enables UltraSPARC-III P-cache and taints the kernel.
