# Research: sources/bpf-next/arch/arc/include/asm/processor.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/processor.h`
Defines per-task `thread_struct`, `task_pt_regs`, kernel-stack register access helpers, `cpu_relax`, and the ARC virtual memory map constants (`TASK_SIZE`, `VMALLOC_START`, `VMALLOC_SIZE`, etc.). Integration role spans scheduler, unwinder, and MM layout. Risk: stack/register helpers depend on exact context-switch frame layout, and VMALLOC sizing couples to page-table geometry.
