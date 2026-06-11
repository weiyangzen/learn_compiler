# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_cfg_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_cfg_regs.h`
`TPC5_CFG` is the TPC5 analogue of the TPC4 config header: kernel tensor descriptors, TID geometry, SRF payloads, execution controls/status, QM-side mirror descriptors, user attributes, and MBIST registers. It integrates as the register-level schema for constructing and launching TPC5 kernels. Risks/study notes: the file is effectively a packed hardware descriptor definition encoded as macros; understanding dimensional semantics requires external users, since only naming conveys structure.
