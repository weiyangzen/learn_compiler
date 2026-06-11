# Research: sources/bpf-next/drivers/scsi/fnic/vnic_scsi.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_scsi.h`
Purpose: FNIC SCSI configuration limits and the device-specific firmware configuration struct. Important symbols/config: min/max/default constants for queue counts, timeouts, throttles, retries, data field sizes, and `struct vnic_fc_config`; mode/feature flags like `VFCF_FCP_SEQ_LVL_ERR`, `VFCF_FIP_CAPABLE`, and FC/FC-NVMe initiator/target bits. Dependencies/integration: used when reading or provisioning controller-specific SCSI/FC configuration via devcmd/device-spec mechanisms. Risks/study notes: this is partly policy and partly ABI; the struct layout and flag values must match firmware expectations.
