# Research: sources/bpf-next/drivers/scsi/snic/snic_trc.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_trc.h`
- Purpose: public tracing interface and macros, with a debugfs-backed implementation when `CONFIG_SCSI_SNIC_DEBUG_FS` is enabled and a logging fallback otherwise.
- Important symbols/deps: `struct snic_trc_data`, `struct snic_trc`, `snic_trace()`, `SNIC_TRC`, `SNIC_TRC_CMD`, `SNIC_TRC_CMD_STATE_FLAGS`.
- Risks/study notes: trace records store raw function-name pointers and kernel values, so output is runtime-specific and not a stable external format; the packed trace entry is intended to be 64 bytes but there is no visible static assert.
