# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw_log.h

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw_log.h`
- Purpose: declares firmware log buffer types, sizing, formatting, and public APIs.
- Important symbols/configuration: `FBNIC_FW_LOG_SIZE` is fixed at 512 KiB; `FBNIC_FW_LOG_FMT` defines userspace/debugfs presentation format; `struct fbnic_fw_log_entry` uses a flexible array `msg[]`; `fbnic_fw_log_ready()` is the readiness predicate.
- Dependencies: used by FW mailbox parser code, debugfs, and devlink reporter mirroring.
- Integration role: lightweight interface boundary around log storage and formatting.
- Risks: `FBNIC_FW_LOG_FMT` embeds field widths/types that must match call sites. Flexible-array entries and the intrusive list make the implementation sensitive to memory layout assumptions.
- Study notes: this header plus `fbnic_fw_log_write()` explains why log timestamps are stored as raw milliseconds and formatted later.
