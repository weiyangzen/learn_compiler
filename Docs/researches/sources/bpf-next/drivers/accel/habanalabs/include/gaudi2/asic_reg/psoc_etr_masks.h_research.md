# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_etr_masks.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_etr_masks.h`
- Auto-generated bitfield definitions for `PSOC_ETR`, an embedded trace router/sink register block consistent with ARM CoreSight ETR-style terminology.
- Key fields program capture size/status, read/write pointers, trigger and mode control, AXI/cache/protection settings, DBA low/high buffer addresses, formatter/flush control, integration-test registers, claim/lock/authentication state, and device/peripheral/component identification fields.
- It pairs with `psoc_etr_regs.h` and would be used by firmware/driver trace plumbing. Risks are typical for trace blocks: control bits are sparse and stateful, lock/auth fields can block writes, and several identification registers are read-only despite looking like normal fields.
