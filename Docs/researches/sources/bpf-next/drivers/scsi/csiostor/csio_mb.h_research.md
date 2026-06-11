# Research: sources/bpf-next/drivers/scsi/csiostor/csio_mb.h

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_mb.h`
- Purpose: mailbox API/header exposing mailbox structures, constants, command-builder prototypes, stats, and the `CSIO_INIT_MBP` initializer macro.
- Important symbols/config: `CSIO_MB_MAX_REGS`, `CSIO_MAX_MB_SIZE`, `CSIO_MB_POLL_FREQ`, `CSIO_MB_DEFAULT_TMO`, enums `csio_dev_master`, `csio_mb_owner`, `csio_dev_state`, `struct csio_mb`, `struct csio_mbm`, and the debug macro `CSIO_DUMP_MB`.
- Dependencies: Linux timer/completion, Chelsio firmware headers `t4fw_api.h`, `t4fw_api_stor.h`, and driver defs.
- Integration role: shared contract for all mailbox producers/consumers. Higher layers allocate `struct csio_mb` from mempools and call these builders before `csio_mb_issue()`.
- Risks: `CSIO_INIT_MBP` hard-resets object metadata and optionally clears the payload buffer; callers must understand when not clearing is intentional. `mb_size` varies per command and drives mailbox copy behavior, so incorrect initialization would corrupt request/response handling.
- Study notes: this header is the index of supported firmware control messages; pair each prototype with its implementation in `csio_mb.c` or with the higher-level caller in lnode/init code.
