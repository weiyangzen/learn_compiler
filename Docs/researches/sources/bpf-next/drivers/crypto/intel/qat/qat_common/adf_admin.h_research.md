# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_admin.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_admin.h`
Public admin API header. Declares admin comms setup/teardown and the major firmware control/query helpers used by the common core, PM, RL, TL, heartbeat, CNV, and anti-rollback paths. Integration role is pure interface surface; callers should treat it as the firmware-control contract.
