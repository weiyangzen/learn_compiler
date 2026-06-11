# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_uclo.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_uclo.h`
Large firmware object/UCLO format header covering UOF/SUOF/MOF container metadata, AE modes, init memory/register records, signed image/auth headers, and loader-related constants. It is the schema backing firmware image parsing and authentication.

This file’s integration role is binary-tooling and firmware-loader ABI rather than datapath execution. Study notes: many structs are serialized file-format overlays; field ordering and sizing are externally constrained and should be treated as binary ABI.
