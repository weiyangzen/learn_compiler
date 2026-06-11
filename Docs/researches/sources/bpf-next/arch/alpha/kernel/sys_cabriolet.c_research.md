# Research: sources/bpf-next/arch/alpha/kernel/sys_cabriolet.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_cabriolet.c`
- Shared platform code for Cabriolet-family systems, covering EB66+/AlphaPC64/PC164/LX164 variants and their interrupt routing plus Super I/O/IDE quirks.
- Important symbols: `common_init_irq`, `pc164_*` interrupt wrappers, `eb66p_map_irq`, `cabriolet_map_irq`, `alphapc164_map_irq`, `cabriolet_enable_ide`, vectors `lx164_mv` and `pc164_mv`.
- Dependencies/integration: depends on CIA/PYXIS init helpers, `pc873xx` Super I/O support, `SMC93x_Init()`, SRM interrupt fallback, and common PCI swizzle.
- Risks/study notes: comments document that PC164 masking hardware is effectively broken, so interrupt recursion is avoided by manipulating `__min_ipl`; several map tables represent different board wirings in one file; IDE enablement is delegated to PC873xx probing and may fail independently of PCI init.
