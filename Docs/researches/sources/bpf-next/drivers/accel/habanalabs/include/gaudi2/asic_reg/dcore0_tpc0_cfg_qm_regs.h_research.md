# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_regs.h`
- Purpose: queue-manager-facing copy of the TPC non-tensor descriptor register layout.
- Important symbols: mirrors the kernel descriptor fields: kernel base address, five TID base/size pairs, `KERNEL_CONFIG`, `KERNEL_ID`, `POWER_LOOP`, `SRF_0..31`, `KERNEL_ID_INC`, and dimension high-bit registers.
- Dependencies/integration: likely the submission-side staging area used by QMAN before the descriptor is consumed by the TPC execution engine; structurally matches `dcore0_tpc0_cfg_kernel_regs.h`.
- Risks/study notes: same packing hazards as the kernel descriptor; because the layout is duplicated with a different base, software should avoid ad hoc hardcoding and instead treat the two blocks as parallel views of the same descriptor schema.
