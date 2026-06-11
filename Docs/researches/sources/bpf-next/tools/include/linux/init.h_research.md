# Research: sources/bpf-next/tools/include/linux/init.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/init.h`
Purpose: tools-side substitutes for init/exit annotations plus boot-parameter registration helpers. Important symbols: `__init`, `__exit`, `__section`, `obs_kernel_param`, `__setup_param`, `__setup`, and `early_param`. Dependencies/integration: includes `linux/compiler.h`; preserves sectioned metadata layout for shared code that declares setup callbacks. Risk/study note: annotations mostly collapse away, but the `.init.setup` section emission remains visible in object layout.
