# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_dbg.h

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_dbg.h`
- Purpose: compile-time/runtime debug macro layer for qla4xxx.
- Important symbols/config: `QL_DEBUG_LEVEL_*`, `DEBUG`, `DEBUG2`, `DEBUG2_3`, `DEBUG3`...`DEBUG9`; `QL_DEBUG_LEVEL_2` is enabled by default in this file.
- Dependencies: relies on global `ql4xextended_error_logging` at runtime for some levels.
- Integration role: controls verbosity gates used throughout the qla4xxx sources, especially `DEBUG2()` in the 83xx code and BSG paths.
- Risks: debug behavior depends on preprocessor defines and a runtime global; typo in comment/messages suggests this is lightly maintained.
- Study notes: understand that many “debug” logs are compiled in but runtime-gated, not fully compiled out.
