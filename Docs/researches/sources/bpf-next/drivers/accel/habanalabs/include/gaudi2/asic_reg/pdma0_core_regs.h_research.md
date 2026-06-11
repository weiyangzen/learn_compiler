# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_regs.h`
Purpose: raw register address map for the PDMA0 core engine.

Important symbols/configuration: addresses for core enable/protection/clocking, HBW/LBW read/write tuning, error reporting, status selectors, power loopback, debug state, E2E credit forcing, L2H compare/mask, idle/APB enabler.

Dependencies: semantic details come from `pdma0_core_masks.h`; per-context programming lives in `pdma0_core_ctx_regs.h`.

Integration role: concrete MMIO surface for engine-wide DMA policy and diagnostics.

Risks: opaque without masks; should be used through helpers aware of the field layouts.

Study notes: line up this file with the masks header to map address groups to behavior.
