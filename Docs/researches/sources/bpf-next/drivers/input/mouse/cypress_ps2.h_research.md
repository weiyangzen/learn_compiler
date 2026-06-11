# Research: sources/bpf-next/drivers/input/mouse/cypress_ps2.h

Source group: `group-002026-5fbfe763299f`
Grouped report: `Docs/researches/groups/group-002026-5fbfe763299f_research.md`

## `sources/bpf-next/drivers/input/mouse/cypress_ps2.h`
Purpose: Shared protocol constants, command encodings, packet bit definitions, and private structs for the Cypress PS/2 driver.

- Important symbols/config:
  `ENCODE_CMD()` / `DECODE_CMD_*()` define the 4-field proprietary command encoding.
  `CYTP_BIT_*` flags track device reporting mode, pressure/absolute state, and high-rate mode.
  Geometry defaults and limits (`CYTP_DEFAULT_WIDTH`, `CYTP_ABS_MAX_X`, `CYTP_MAX_PRESSURE`) seed capability setup when metrics are unavailable.
- Dependencies:
  Includes `psmouse.h` and defines data structures consumed directly by `cypress_ps2.c`.
- Integration role:
  Acts as the protocol contract between the PS/2 transport implementation and the generic `psmouse` stack.
  Exposes only two public functions: `cypress_detect()` and `cypress_init()`.
- Risks:
  Several macro names/values appear firmware-specific and immutable; incorrect constants would break command transport entirely.
  `CYTP_MAX_MT_SLOTS` is fixed at 2 despite some packet/header logic recognizing larger contact counts.
- Study notes:
  The header cleanly separates wire-level command encoding from runtime state (`struct cytp_data`) and decoded packet state (`struct cytp_report_data`).
  Many commands are defined but not implemented in the visible `.c` file, so the supported subset is smaller than the protocol surface.
