# Research: sources/bpf-next/arch/hexagon/include/asm/setup.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/setup.h`
Purpose: boot/setup declarations. Key items: exports `external_cmdline_buffer` and `setup_arch_memory()`. Dependencies/integration: included by setup and MM init paths, plus `uapi/asm/setup.h`. Risks/study: `external_cmdline_buffer` is declared as a single `char`, but used as a buffer symbol address from assembly; that’s intentional linker-style usage, not a scalar variable.
