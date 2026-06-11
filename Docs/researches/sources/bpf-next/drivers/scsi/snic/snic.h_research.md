# Research: sources/bpf-next/drivers/scsi/snic/snic.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic.h`
- Purpose: central SNIC driver header defining driver identity, logging, command state/flag bits, major data structures (`struct snic`, `struct snic_global`, `struct snic_fw_info`), and cross-file function declarations.
- Important symbols/deps: `CMD_*` accessors for per-command private state, extensive IO/reset/abort flag bits, queue/count constants, interrupt indexes, and the cacheline-partitioned layout of `struct snic`; depends on discovery, IO, resource, tracing, stats, and vNIC headers.
- Risks/study notes: state management is spread across many bit flags and multiple locks (`snic_lock`, `io_req_lock[]`, `spl_cmd_lock`, `wq_lock[]`), so correctness depends on consistent lock/flag discipline across the whole module.
