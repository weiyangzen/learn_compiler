# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_kernel_tensor_0_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_kernel_tensor_0_regs.h`
- Purpose: register map for tensor descriptor slot 0 of a TPC kernel configuration.
- Important symbols: `BASE_ADDR_{LOW,HIGH}`, `PADDING_VALUE`, `TENSOR_CONFIG`, per-dimension `DIM_{0..4}_{SIZE,STRIDE}`, `PREF_STRIDE`, and `DIM_*_SIZE_STRIDE_HIGH`.
- Dependencies/integration: complements the non-tensor kernel descriptor in `dcore0_tpc0_cfg_kernel_regs.h`; driver code must combine these tensor settings with kernel/TID state before executing the TPC.
- Risks/study notes: size/stride high-word registers imply packed upper bits rather than separate 64-bit values; only tensor 0 is present in this subset, so broader tensor-slot layout must be inferred elsewhere, not here.
