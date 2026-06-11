# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-reg.h

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-reg.h`
- Purpose: central register/bitfield contract for the `em28xx` family, including endpoints, chip IDs, GPIO/I2C/IR/TS registers, and built-in decoder constants.
- Important symbols: `EM28XX_R06_I2C_CLK`, `EM28XX_R0F_XCLK`, `EM28XX_R27_OUTFMT`, `EM2874_R5F_TS_ENABLE`, `EM2874_R80_GPIO_P0_CTRL`, `enum em28xx_chip_id`, plus many format and GPIO masks.
- Dependencies/integration: included by [em28xx.h](sources/bpf-next/drivers/media/usb/em28xx/em28xx.h) and then consumed across video/DVB/input/I2C code; these values are effectively the ABI between driver logic and bridge silicon.
- Risks/study notes: comments already document chip-family divergence and register reuse, especially around `0x34/0x35` and camera-bridge behavior. This file is the fastest way to decode “magic” writes elsewhere, but some fields are only partially understood.
