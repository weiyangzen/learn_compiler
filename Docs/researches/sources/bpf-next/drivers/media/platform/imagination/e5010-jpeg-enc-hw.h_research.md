# Research: sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc-hw.h

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc-hw.h`
- Public prototypes for the E5010 MMIO helper layer.
- Key symbols: enable/clear/addr/size/stride/QP/reset/MMU/IRQ helper declarations.
- Dependencies: `e5010-core-regs.h`, `e5010-mmu-regs.h`.
- Integration role: isolates register-level implementation from the V4L2 driver source.
- Visible risks: header reflects the manual clock-gating API bug from the implementation only indirectly; otherwise purely declarative.
- Study notes: use this file to understand the minimal hardware operations exposed upward.
