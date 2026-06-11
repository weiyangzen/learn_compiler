# Research: sources/bpf-next/drivers/mmc/host/mvsdio.h

Source group: `group-002319-bcc39caae687`
Grouped report: `Docs/researches/groups/group-002319-bcc39caae687_research.md`

## `sources/bpf-next/drivers/mmc/host/mvsdio.h`
- Purpose: register map and bit definitions for the Marvell SDIO host used by `mvsdio.c`.
- Important symbols/configuration: register offsets for command/response, FIFO, interrupt, Auto-CMD12, clock divider, and MBUS windows. Command encoding macros (`MVSD_CMD_*`), transfer mode bits (`MVSD_XFER_MODE_*`), host control fields, normal/error interrupt bits, and Auto-CMD12 error bits define almost all hardware ABI used in the `.c` file.
- Dependencies/integration: included only by `mvsdio.c` in the provided subset. The driver’s response decoding and interrupt handling logic directly matches these constants.
- Risks: several fields are non-obvious semantically, e.g. `MVSD_UNEXPECTED_RESP`, `MVSD_XFER_MODE_INT_CHK_EN`, and `MVSD_HOST_CTRL_TMOUT(x)`. Misreading these would distort how the driver sequences interrupts or power/clock control.
- Study notes: keep this header open when reading `mvsdio.c`; the code is concise, and most meaning is encoded in these macros rather than comments.
