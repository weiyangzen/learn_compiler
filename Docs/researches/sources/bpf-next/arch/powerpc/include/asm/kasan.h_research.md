# Research: sources/bpf-next/arch/powerpc/include/asm/kasan.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kasan.h`
PowerPC KASAN layout header: it selects symbol naming (`_GLOBAL_KASAN`, `EXPORT_SYMBOL_KASAN`) based on compiler support for memintrinsic prefixing, and defines shadow-memory geometry from `PAGE_OFFSET`, `CONFIG_KASAN_SHADOW_OFFSET`, and PPC mode/config. Key symbols are `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_KERN_START`, `KASAN_SHADOW_START/END`, plus init hooks such as `kasan_early_init()` and region/page-table helpers. Dependencies are `asm/page.h`, `linux/sizes.h`, and config knobs like `CONFIG_EXECMEM`, `CONFIG_PPC32`, `CONFIG_PPC_BOOK3S_64`; integration role is to keep C and asm code aligned on shadow address calculations. Risk/study note: shadow-end constants are architecture-specific and non-obvious, so any VA-space change or new MMU mode must audit these formulas and the stubbed-out non-KASAN path.
