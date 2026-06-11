# Research: sources/bpf-next/drivers/input/Kconfig

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/input/Kconfig`
Purpose: top-level Kconfig menu for the Linux input subsystem.

Important symbols and configuration:
- `CONFIG_INPUT` is the master switch; defaults to `y`.
- User-facing interface options include `INPUT_MOUSEDEV`, `INPUT_JOYDEV`, `INPUT_EVDEV`, `INPUT_APMPOWER`.
- Library/helper options: `INPUT_FF_MEMLESS`, `INPUT_SPARSEKMAP`, `INPUT_MATRIXKMAP`, hidden `INPUT_VIVALDIFMAP`.
- Pulls in subordinate Kconfig trees for keyboard, mouse, joystick, tablet, touchscreen, misc, `rmi4`, `serio`, `gameport`.

Dependencies:
- Standard Kconfig dependencies such as `LEDS_CLASS`, `APM_EMULATION`, `KUNIT`.

Integration role:
- Organizes the input subsystem build matrix and feature exposure.
- `INPUT_APMPOWER` here is what enables the `apm-power.c` bridge module.

Risks:
- Hidden/defaulted options mean some features are transitively enabled by other drivers rather than selected directly.
- `INPUT` disabled removes the entire input stack and all submenu logic under `if INPUT`.

Study notes:
- For this subset, the main tie-in is that `INPUT_APMPOWER` depends on both input and APM emulation.
- The file is declarative; behavior lives in `Makefile` and individual drivers.
