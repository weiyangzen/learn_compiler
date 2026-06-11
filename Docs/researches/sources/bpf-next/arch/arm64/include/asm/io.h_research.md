# Research: sources/bpf-next/arch/arm64/include/asm/io.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/io.h`
Purpose: arm64 MMIO accessors, I/O barriers, write-combining copy helpers, and ioremap variants. Key symbols: `__raw_read*/write*`, `__iormb/__iowmb`, `__iowrite32_copy`, `__iowrite64_copy`, `ioremap*`, `ioremap_cache()`, `arm64_ioremap_prot_hook_register()`, `arm64_is_protected_mmio()`. Depends on barriers, alternatives, cpufeatures, memory/pgtable helpers, and RSI for Realm-aware MMIO; integrates with all device-driver MMIO and mapping code. Risks/study: raw accessors are native-endian, device loads may be patched to acquire forms for errata, and the copy helpers are explicitly tuned for contiguous WC stores plus `dgh()` hints.
