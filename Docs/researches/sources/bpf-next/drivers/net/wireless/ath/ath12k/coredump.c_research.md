# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/coredump.c

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/coredump.c`
- Purpose: tiny coredump bridge between crash handling and Linux `devcoredump`.
- Important symbols/config:
  - `ath12k_coredump_get_dump_type()`: maps QMI target memory region types to dump TLV types, skipping BDF/CALDB and flagging unknown types as `FW_CRASH_DUMP_TYPE_MAX`.
  - `ath12k_coredump_upload()`: submits `ab->dump_data` to `dev_coredumpv()` and relinquishes ownership.
  - `ath12k_coredump_collect()`: delegates collection to HIF via `ath12k_hif_coredump_download()`.
- Dependencies: HIF download implementation, `devcoredump`, `ath12k_base.dump_work/dump_data`.
- Integration role: used by recovery in `core.c` (`ath12k_coredump_collect()` before reset) and by background upload work item.
- Risks:
  - Ownership transfer is explicit; double-use of `ab->dump_data` after `dev_coredumpv()` would be invalid.
  - Unknown target memory types return a sentinel, so callers must filter appropriately.
- Study notes: this file is intentionally narrow; actual dump population happens elsewhere.
