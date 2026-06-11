# Research: sources/bpf-next/drivers/scsi/st_options.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/st_options.h`
- Purpose: compile-time defaults for tape-driver behavior.
- Important symbols: `TRY_DIRECT_IO`, `ST_NOWAIT`, `ST_IN_FILE_POS`, `ST_RECOVERED_WRITE_FATAL`, `ST_DEFAULT_BLOCK`, buffer/SG sizing (`ST_FIXED_BUFFER_BLOCKS`, `ST_MAX_SG`, `ST_FIRST_SG`, `ST_FIRST_ORDER`), and per-drive default policies such as `ST_TWO_FM`, `ST_BUFFER_WRITES`, `ST_ASYNC_WRITES`, `ST_READ_AHEAD`, `ST_AUTO_LOCK`, `ST_FAST_MTEOM`, `ST_SCSI2LOGICAL`, `ST_SYSV`, `ST_SILI`, `ST_BLOCK_SECONDS`.
- Dependencies: standalone configuration header.
- Integration role: seeds runtime defaults consumed by `st.c` during initialization and option validation.
- Risks: these macros materially change driver behavior and some comments call out semantic tradeoffs, especially around async writes, file positioning, and end-of-medium detection.
- Study notes: many ioctl-settable behaviors in `st.c` begin from these compile-time defaults, so this file is the baseline policy source.
