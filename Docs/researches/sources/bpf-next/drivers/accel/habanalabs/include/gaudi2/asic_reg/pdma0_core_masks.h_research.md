# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_masks.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_masks.h`
Purpose: field-mask header for the PDMA0 core engine, giving semantic meaning to engine-global control, status, error, debug, and power-loopback registers.

Important symbols/configuration: enable/halt/flush in `CFG_0/1`; protection and clock gating; HBW/LBW read/write max outstanding, sizes, cache hints, inflights, rate limiting; completion write AWUSER; error config/cause; engine busy/halt status; diagnostic context/address selectors; power-loopback control/status; deep debug fullness/FSM bits; E2E credit forcing; L2H compare/mask; idle indication mask.

Dependencies: pairs with `pdma0_core_regs.h`; `gaudi2_regs.h` derives useful offsets from some of these base registers.

Integration role: essential for initializing the PDMA engine, setting bus policy, reading live status, and decoding engine/fabric faults.

Risks: multiple performance and correctness knobs coexist here. For example, cache, outstanding-count, and rate-limit settings affect throughput; halt/flush/prot/err-stop bits affect recovery semantics. Error-cause decoding is necessary to avoid masking true fabric issues.

Study notes: most operationally critical fields are `CFG_1`, read/write HBW/LBW tuning, `ERR_CFG/CAUSE`, `STS0/1`, and the debug/status selectors. This file is the best high-level behavioral description of PDMA in the prompt.
