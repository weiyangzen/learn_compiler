# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cfg_masks.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cfg_masks.h`
- Auto-generated bitfield definitions for the `TPC0_CFG` block, by far the richest control surface in this subset.
- Important content: tensor descriptor fields for kernel and QM paths (`BASE_ADDR`, `PADDING_VALUE`, `TENSOR_CONFIG`, per-dimension size/stride/base-offset for tensors 0-7); kernel launch metadata (`KERNEL_BASE_ADDRESS`, TID base/size dims, `SRF`, `KERNEL_CONFIG`, sync-object message); execution/runtime controls (`ROUND_CSR`, TBUF/SM/config-base addresses, flags, status, `TPC_CMD`, execute/stall, icache base, MSS config, interrupt cause/mask, TSB config); address-user fields (`ARUSER/AWUSER`) carrying ASID/MMBP metadata; MBIST control/pattern/memory status.
- Integration role: used with `tpc0_cfg_regs.h` to pack software command descriptors and runtime controls for one tensor processor core. Risks are very high because the header is enormous, highly repetitive, and mixes descriptor programming, execution control, MMU context, and self-test bits in one namespace. Study notes: break it into four mental models: kernel descriptors, QM descriptors, runtime/interrupt control, and MBIST/service fields.
