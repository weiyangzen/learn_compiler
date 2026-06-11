# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_kdma_cgm_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_kdma_cgm_regs.h`
Minimal register map for `ARC_FARM_KDMA_KDMA_CGM` (`QMAN_CGM` prototype). Only three addresses are present: `CFG`, `STS`, and `CFG1`, indicating a small clock-gating or clock-management sub-block rather than a full engine. Dependency is conceptual on surrounding KDMA/QMAN code, but no masks are provided in this prompt. Integration role is likely enable/status tuning for the KDMA queue manager clock domain. Risk: without masks or comments, consumers must source bit meanings elsewhere; this header is purely addressing.
