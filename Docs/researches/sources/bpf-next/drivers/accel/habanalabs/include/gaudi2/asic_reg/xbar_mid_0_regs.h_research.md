# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/xbar_mid_0_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/xbar_mid_0_regs.h`
Purpose: address map for another Gaudi2 crossbar instance, `XBAR_MID_0`.

Important symbols/configuration: the register set is effectively the same schema as `xbar_edge_0_regs.h`: LBW/DBG decode windows, internal address selectors, EMEM and HIF placement, MMU/HBM controls, rate limiting, credits, upscale/down-conversion, and LFSR-related registers.

Dependencies: same programming model as `xbar_edge_0_regs.h`; differing addresses imply a different XBAR tile/instance.

Integration role: provides the same routing/arbitration controls for the “mid” crossbar instance in the fabric topology.

Risks: because the shape is nearly identical to `XBAR_EDGE_0`, copy/paste programming bugs across instances are a concern. Instance confusion would be hard to detect from register names alone if code abstracts only by suffix.

Study notes: useful as evidence that Gaudi2 XBAR blocks share a common prototype. Any driver abstractions should probably be table-driven over base addresses rather than open-coded per instance.
