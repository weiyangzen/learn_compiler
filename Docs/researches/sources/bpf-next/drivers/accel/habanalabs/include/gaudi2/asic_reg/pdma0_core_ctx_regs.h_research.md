# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_ctx_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_ctx_regs.h`
Purpose: context-descriptor programming surface for PDMA0 DMA operations.

Important symbols/configuration: rate limiting and power loopback; tensor-engine row count; context index/auto-increment; control register; multi-dimensional source/destination sizes and strides; completion write address/data; source/destination offsets and bases; final `COMMIT` register.

Dependencies: works with PDMA core global registers (`pdma0_core_regs.h`) and AXUSER attributes (`pdma0_core_ctx_axuser_regs.h`).

Integration role: describes individual DMA transfer contexts, including linear/strided geometry, base pointers, completion writeback, and commit semantics.

Risks: many related size/stride/base fields must be programmed consistently. The presence of indexed context selection suggests races are possible if host code updates the wrong active context slot.

Study notes: this is the per-transfer/per-context programming model, while `pdma0_core_regs.h` is the engine-global policy/status plane.
