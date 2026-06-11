# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_axuser_secured_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_axuser_secured_regs.h`
Purpose: AXUSER sideband-attribute block for secured PDMA0 QM traffic.

Important symbols/configuration: same ASID/MMU/QoS/override register set as the non-secured variant.

Dependencies: paired with the non-secured block and the PDMA QM engine.

Integration role: separates attribute policy for secured queue-manager transactions.

Risks: secured and non-secured attribute programming must remain intentionally distinct, especially around ASID/MMU bypass and ordering.

Study notes: expect software to share programming code between secure/non-secure bases with different policy inputs.
