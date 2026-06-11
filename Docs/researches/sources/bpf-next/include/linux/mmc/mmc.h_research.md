# Research: sources/bpf-next/include/linux/mmc/mmc.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/mmc.h`
- Purpose: protocol constants and helpers for native MMC/eMMC commands, status bits, EXT_CSD fields, erase arguments, and bus/timing capability encodings.
- Important symbols/config:
  - Command opcodes for core MMC classes (`MMC_GO_IDLE_STATE`, `MMC_SWITCH`, `MMC_SEND_EXT_CSD`, `MMC_READ/WRITE_*`, erase/lock/app/CQ commands).
  - Helpers: `mmc_op_multi()` and `mmc_op_tuning()`.
  - R1/R1 SPI status bit definitions and `mmc_ready_for_data()`.
  - Card command class bits (`CCC_*`), CSD structure/spec versions, and a large set of `EXT_CSD_*` byte offsets and bit masks.
  - Switch access modes (`MMC_SWITCH_MODE_*`) and erase/trim/discard arguments (`MMC_*_ARG`).
- Dependencies/integration:
  - Consumed by MMC core, host drivers, block layer, and card parsing code in `mmc/card.h`.
- Risks:
  - These numeric constants are the protocol ABI; mistakes are catastrophic but often compile cleanly.
  - Many EXT_CSD fields share nearby numeric offsets; confusing raw offsets with decoded meanings is easy.
- Study notes:
  - Best read alongside `mmc/core.h` and `mmc/card.h`: this file supplies wire-level constants, those files supply execution containers and decoded state.
