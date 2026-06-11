# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore3_mme_ctrl_lo_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore3_mme_ctrl_lo_regs.h`
- Purpose: low-level control register map for the DCORE3 MME controller.
- Important symbols: same schema as the DCORE1 MME controller: architectural status/command, sync-object programming, SS selectors, QM stall/logging, EUS/PCU throttling and dummy data, protection, interrupt handling, EU RL config, and debug registers.
- Dependencies/integration: per-dcore replicated control aperture for another MME instance, enabling software reuse across dcores with only base-address differences.
- Risks/study notes: the close mirror of `dcore1_mme_ctrl_lo_regs.h` makes abstraction attractive and manual duplication risky; any per-dcore behavioral difference is not visible in this header, so consumers should not infer one without other evidence.
