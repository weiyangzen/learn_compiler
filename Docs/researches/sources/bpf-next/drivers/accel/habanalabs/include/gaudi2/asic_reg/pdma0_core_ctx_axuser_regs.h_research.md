# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_ctx_axuser_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_ctx_axuser_regs.h`
Purpose: AXUSER sideband-attribute registers for PDMA0 core context traffic.

Important symbols/configuration: standard HB/LB AXUSER knobs: ASID, MMU bypass, strong order, no-snoop, write reduction, read atomic, QoS, core/page tagging, E2E coord, override words, LB coord/lock/override.

Dependencies: complements PDMA core/context programming in `pdma0_core_ctx_regs.h` and `pdma0_core_regs.h`.

Integration role: lets software define how PDMA context-generated memory transactions are tagged for translation, coherency, and routing.

Risks: wrong ASID/MMU-bypass or ordering attributes can corrupt address-space isolation or memory semantics.

Study notes: same AXUSER template appears throughout the ASIC; good candidate for shared helper abstractions.
