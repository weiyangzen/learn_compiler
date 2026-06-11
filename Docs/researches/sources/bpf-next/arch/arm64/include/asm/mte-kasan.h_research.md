# Research: sources/bpf-next/arch/arm64/include/asm/mte-kasan.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mte-kasan.h`
- Purpose: MTE operations needed by KASAN HW tags mode, including TCO control, tag reads/writes, random-tag generation, and bulk tag initialization.
- Key symbols/config: async-mode static key `mte_async_or_asymm_mode`, `mte_{enable,disable}_tco()`, `mte_get_{ptr,mem,random}_tag()`, `mte_set_mem_tag_range()`, and kernel mode selectors like `mte_enable_kernel_{sync,async,asymm}`.
- Integration/risk/study: depends on `mte-def.h`, cpufeatures, and optional `CONFIG_KASAN_HW_TAGS`; `mte_set_mem_tag_range()` is performance-sensitive and uses DC GVA/GZVA block sizing, so it is a good study target.
