# Research: sources/bpf-next/arch/powerpc/include/asm/ehv_pic.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ehv_pic.h`
Purpose: private definitions for the Freescale e500 hypervisor PIC. It describes controller state and a few vector-priority bit encodings.
Key symbols/config: `NR_EHV_PIC_INTS`, `struct ehv_pic`, `EHV_PIC_VECPRI_*`, `ehv_pic_init()`, `ehv_pic_get_irq()`.
Integration/risk/study: Compact controller-private interface, likely used by the IRQ chip implementation.
