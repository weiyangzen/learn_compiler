# Research: sources/bpf-next/drivers/scsi/snic/snic_scsi.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_scsi.c`
- Purpose: core SCSI datapath and error handling: queueing normal IO, decoding firmware completions, implementing abort/device-reset/host-reset flows, and forcing cleanup on reset/shutdown/target removal.
- Important symbols/deps: `snic_queuecommand`, `snic_issue_scsi_req`, `snic_icmnd_cmpl_handler`, `snic_abort_cmd`, `snic_device_reset`, `snic_reset`, `snic_host_reset`, `snic_shutdown_scsi_cleanup`, `snic_tgt_scsi_abort_io`; depends on per-command private state macros from `snic.h`, request alloc/free from `snic_io.c`, target objects from discovery, and the SNIC firmware protocol.
- Risks/study notes: this file carries most concurrency complexity, with many interleavings between normal completion and TM/reset paths; correctness depends on hashed IO locks, state transitions, and flag bits staying consistent; cleanup paths deliberately synthesize SCSI results like `DID_ERROR` or `DID_TRANSPORT_DISRUPTED` when firmware does not finish outstanding work.
