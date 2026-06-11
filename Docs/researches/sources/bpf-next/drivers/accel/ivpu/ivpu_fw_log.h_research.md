# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_fw_log.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_fw_log.h`
- Purpose: public FW log levels, buffer sizes, and function declarations.
- Important symbols: log level constants, verbose/critical BO sizes, `ivpu_fw_log_level`.
- Dependencies/integration: sizes feed FW memory allocation in `ivpu_fw.c`; API is used by coredump/debugfs/error paths.
- Risks/study notes: log buffer sizing materially affects memory use and coredump size.
