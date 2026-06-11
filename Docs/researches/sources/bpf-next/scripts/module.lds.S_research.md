# Research: sources/bpf-next/scripts/module.lds.S

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/module.lds.S`
Common linker script fragment for modules, defining discarded sections, ksymtab/crc/flag tables, ctor/init-array layout, exception/bug/jump tables, codetag handling, and default `.text/.data/.bss/.rodata` grouping. It is ABI-relevant because it shapes module section layout consumed by loaders and tooling; risks are architectural overrides via `<asm/module.lds.h>` and tight coupling to section names emitted elsewhere.
