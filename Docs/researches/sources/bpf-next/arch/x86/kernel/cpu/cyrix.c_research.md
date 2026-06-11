# Research: sources/bpf-next/arch/x86/kernel/cpu/cyrix.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/cyrix.c`
- Purpose: vendor-specific init for Cyrix and NSC/Geode processors, including CPUID enablement on old parts, model identification through proprietary registers, cache/writeback tuning, and workaround setup.
- Important symbols: `__do_cyrix_devid()`, `check_cx686_slop()`, `set_cx86_reorder()`, `set_cx86_memwb()`, `geode_configure()`, `cyrix_identify()`, and registered `cyrix_cpu_dev` / `nsc_cpu_dev`.
- Hardware dependencies: uses Cyrix-specific CCR/DIR registers via `getCx86()`/`setCx86()`, some PCI direct config access for MediaGX companion detection, CR0 write-through/no-writeback control, and 32-bit-era quirks like `isa_dma_bridge_buggy`.
- Integration role: `cyrix_identify()` can recognize some CPUs even when CPUID is disabled and can turn CPUID on. `init_cyrix()` then translates proprietary IDs into generic feature bits such as `X86_FEATURE_CYRIX_ARR`, `X86_FEATURE_CXMMX`, `X86_FEATURE_3DNOW`, and `X86_BUG_COMA`.
- Risks: this code directly flips undocumented or vendor-private control bits and is full of family/model/stepping heuristics. Much of it is legacy-oriented and harder to validate on modern systems or virtualized environments.
- Study notes: this file is a good example of pre-standardized x86 vendor support. The most important structural idea is that it converts non-CPUID hardware knowledge into normal `cpuinfo_x86` fields and generic capability bits.
