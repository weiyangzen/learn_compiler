# Research: sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_debug.h

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_debug.h`
- Purpose: debug-level definitions and logging interfaces.
- Important symbols: bitmask levels (`LOG_IO`, `LOG_TGT`, `LOG_HBA`, `LOG_ELS`, `LOG_MISC`, `LOG_ALL`), fast macros for ELS/MISC logging, and `__printf`-annotated declarations for the typed debug helpers.
- Integration/risk/study notes: the macros emit raw `pr_info`, while the helper functions preserve SCSI host context. Log-level values are ABI-stable only inside the module but exposed via the `debug_logging` module parameter.
