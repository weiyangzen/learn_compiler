# Research: sources/bpf-next/fs/proc/interrupts.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/interrupts.c`
- Purpose: registers `/proc/interrupts` as a seq_file over IRQ indices.
- Important symbols/config: `int_seq_start/next/stop`, `int_seq_ops`, `proc_interrupts_init()`, `fs_initcall`. Output rendering is delegated to external `show_interrupts`.
- Dependencies/integration: depends on generic seq_file helpers and IRQ core (`irq_get_nr_irqs()`); `proc_create_seq()` wires it into procfs.
- Risks/study notes: minimal local logic. The main detail is that sequence positions run from `0` through `irq_get_nr_irqs()`, so the show callback must interpret position `0` correctly if it emits headers.
