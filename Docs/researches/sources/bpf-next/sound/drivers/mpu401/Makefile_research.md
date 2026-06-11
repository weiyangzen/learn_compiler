# Research: sources/bpf-next/sound/drivers/mpu401/Makefile

Source group: `group-004212-5d999dc399c4`
Grouped report: `Docs/researches/groups/group-004212-5d999dc399c4_research.md`

## `sources/bpf-next/sound/drivers/mpu401/Makefile`
Purpose: Kbuild mapping for generic MPU-401 support.

Important symbols/configuration:
- `snd-mpu401-y := mpu401.o`
- `snd-mpu401-uart-y := mpu401_uart.o`
- `obj-$(CONFIG_SND_MPU401_UART)` builds the UART helper module/object.
- `obj-$(CONFIG_SND_MPU401)` builds the generic driver.

Dependencies/integration:
- Mirrors `SND_MPU401` and `SND_MPU401_UART` from Kconfig.
- Splits board-level probe code (`mpu401.c`) from UART transport/core implementation (`mpu401_uart.c`).

Integration role:
- Build glue for the MPU-401 driver stack.

Risks:
- None beyond normal Kbuild symbol/object alignment.

Study notes:
- The split strongly suggests `mpu401.c` is discovery/wiring and `mpu401_uart.c` is reusable transport logic.
