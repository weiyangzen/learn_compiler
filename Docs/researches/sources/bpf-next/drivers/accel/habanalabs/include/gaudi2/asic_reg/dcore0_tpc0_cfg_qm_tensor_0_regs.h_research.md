# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_tensor_0_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_tensor_0_regs.h`
- Purpose: QM-side tensor descriptor 0 register map for TPC submissions.
- Important symbols: exact tensor-schema mirror of the config-side tensor block: base address, padding/config, dimension sizes/strides, preferred stride, and high-bit packing registers.
- Dependencies/integration: pairs with `dcore0_tpc0_cfg_qm_regs.h` to describe a full queued TPC launch; the duplicated schema implies software can serialize one descriptor format into either execution or queue-manager aperture.
- Risks/study notes: split/high registers remain the main correctness hazard; as with the config-side file, this subset exposes only tensor slot 0.
