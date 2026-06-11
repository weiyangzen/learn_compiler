# Research: sources/bpf-next/include/linux/mmc/sdio.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/sdio.h`
- Purpose: SDIO protocol constants for commands, R4/R5 status, CCCR/FBR register definitions, and bus/speed capability bits.
- Important symbols/config:
  - SDIO command opcodes: `SD_IO_SEND_OP_COND`, `SD_IO_RW_DIRECT`, `SD_IO_RW_EXTENDED`.
  - R4 capability/status bits and R5 error/state bits.
  - CCCR register offsets and fields for bus width, interrupt enable/pending, suspend/resume, power, speed/UHS, drive strength, and async interrupt support.
  - FBR register offsets/fields for per-function standard interface, power, CIS/CSA, and block size.
- Dependencies/integration:
  - Consumed by SDIO core and function drivers implementing register IO and feature negotiation.
- Risks:
  - RW_DIRECT/RW_EXTENDED argument formats are described only in comments here; callers must encode correctly.
  - CCCR vs FBR address spaces are easy to conflate.
- Study notes:
  - Pair with `sdio_func.h`: this file gives the register vocabulary, `sdio_func.h` gives the driver-facing API.
