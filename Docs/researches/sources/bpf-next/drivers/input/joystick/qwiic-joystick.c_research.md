# Research: sources/bpf-next/drivers/input/joystick/qwiic-joystick.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/qwiic-joystick.c`
- Purpose: I2C polling driver for the SparkFun Qwiic Joystick breakout.
- Important symbols/config: reads firmware version from `QWIIC_JSK_REG_VERS`, live state from `QWIIC_JSK_REG_DATA`; `struct qwiic_data` packs big-endian 10-bit X/Y plus thumb button; fixed polling intervals 8/16/32 ms.
- Dependencies/integration: SMBus block-read support, input polling API, optional OF match `"sparkfun,qwiic-joystick"`.
- Risks/study notes: polling callback silently drops short reads; axis conversion right-shifts BE16 values by 6 to expose a 10-bit range; button is active-low (`!data.thumb`).
