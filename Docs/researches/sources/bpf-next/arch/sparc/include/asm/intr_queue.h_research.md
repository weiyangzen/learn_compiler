# Research: sources/bpf-next/arch/sparc/include/asm/intr_queue.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/intr_queue.h`
- Purpose: names sun4v interrupt-queue head/tail register offsets accessed through `ASI_QUEUE`.
- Key symbols/config: `INTRQ_*_HEAD` and `INTRQ_*_TAIL` for CPU, device, resumable, and non-resumable mondo queues.
- Dependencies/integration: low-level interrupt delivery/queue management code uses these offsets when programming or polling queue registers.
- Risks/study notes: pure offsets only; correctness depends entirely on matching the right queue type and ASI.
