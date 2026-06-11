# Research: sources/bpf-next/arch/hexagon/kernel/asm-offsets.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/asm-offsets.c`
Purpose: generates C-to-assembly offset constants. Key items: emits offsets for `pt_regs`, `thread_info`, `hexagon_switch_stack`, `task_struct`, and `thread_struct`; also emits sizes and page/thread constants. Dependencies/integration: consumed by `vm_entry.S`, `vm_switch.S`, linker script, and other assembly. Risks/study: any struct layout change here is assembly ABI-sensitive.
