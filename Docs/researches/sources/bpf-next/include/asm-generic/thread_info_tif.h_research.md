# Research: sources/bpf-next/include/asm-generic/thread_info_tif.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/thread_info_tif.h`
- Purpose: generic thread-information flag numbering and masks.
- Key symbols: `TIF_*` and `_TIF_*` for resched, signals, uprobe, patching, RSEQ, hrtimer rearm, plus optional lazy/polling/restore-sigmask bits.
- Dependencies/integration: used by low-level entry/exit, scheduler, signal delivery, livepatch, and restartable-sequences code.
- Risks/study notes: bit positions are ABI-like within kernel low-level code; comments reserve bits 16-31 for arch-specific use.
