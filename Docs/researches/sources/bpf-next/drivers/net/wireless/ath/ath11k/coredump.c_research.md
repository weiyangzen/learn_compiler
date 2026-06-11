# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/coredump.c

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/coredump.c`
- Purpose: Minimal coredump glue: map firmware region types to ath11k dump types, trigger HIF-side dump collection, and upload completed dumps via `dev_coredumpv`.
- Important symbols/config: `ath11k_coredump_get_dump_type()`, `ath11k_coredump_collect()`, `ath11k_coredump_upload()`.
- Dependencies: `devcoredump` API and HIF-provided dump download routine (`ath11k_hif_coredump_download`).
- Integration role: Used by reset/recovery code in `core.c`; dump memory is collected before reconfiguration and uploaded asynchronously on `dump_work`.
- Risks: `dev_coredumpv()` takes ownership of `ab->dump_data`; callers must respect that transfer. Only some region types are surfaced, with BDF/CALDB explicitly ignored.
- Study notes: The interesting logic is elsewhere, likely in HIF-specific dump collection; this file is mostly dispatch/ownership handling.
