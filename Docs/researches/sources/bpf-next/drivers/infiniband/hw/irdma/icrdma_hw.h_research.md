# Research: sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_hw.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_hw.h`
- Purpose: declares gen2 register offsets, bitfields, DB region layout, and a small set of capability constants.
- Important symbols/configuration: PF/VF queue registers, `GLINT_DYN_CTL`, `GLINT_CEQCTL`, `PFHMC_PDINV`, `GLINT_RATE`, and bit encodings such as `ICRDMA_CQPSQ_CQ_CQID`.
- Dependencies: included by `icrdma_hw.c`; also includes common `irdma.h`.
- Integration role: hardware description header for the ice-based gen2 implementation.
- Risks/study notes: `VFPE_CQARM1` appears duplicated, which is harmless if identical but worth noting. Capability constants here are intentionally sparse compared with gen1/gen3 because more attributes are generic or filled elsewhere.
