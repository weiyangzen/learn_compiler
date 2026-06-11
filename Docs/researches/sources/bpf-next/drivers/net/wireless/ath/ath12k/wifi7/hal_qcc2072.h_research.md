# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcc2072.h

Source group: `group-002743-6699caecb232`
Grouped report: `Docs/researches/groups/group-002743-6699caecb232_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcc2072.h`
- Purpose: small declaration header for the QCC2072 HAL backend.
- Important symbols/configuration: exports `qcc2072_regs`, `hal_qcc2072_ops`, and two RX-descriptor offset helpers.
- Dependencies: includes the generic `../hal.h` and local `wifi7/hal.h`.
- Integration role: lets the common HAL initializer in `hal.c` bind `ATH12K_HW_QCC2072_HW10` to the QCC2072 ops/register table.
- Risks: unlike the other local headers shown, this file has no include guard, so it relies on declarations being idempotent.
- Study notes: there is no logic here; use it as an index to jump into `hal_qcc2072.c`.
