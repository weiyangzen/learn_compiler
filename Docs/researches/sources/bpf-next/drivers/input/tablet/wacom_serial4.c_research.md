# Research: sources/bpf-next/drivers/input/tablet/wacom_serial4.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/tablet/wacom_serial4.c`
- Purpose: serio driver for Wacom protocol IV serial tablets.
- Important symbols/config: command strings for model/config/coordinate queries and runtime setup; `struct wacom` stores command-response state, tablet capabilities, current tool, packet buffer, and parsed limits; `wacom_interrupt()` multiplexes ASCII command responses and 7-byte binary packets; `wacom_handle_model_response()` derives model-specific flags like `F_COVERS_SCREEN`, `F_HAS_STYLUS2`, `F_HAS_SCROLLWHEEL`.
- Dependencies/integration: binds to `SERIO_RS232` + `SERIO_WACOM_IV`, uses `serio_write/open/close`, and registers a normal input device after probing/initial setup.
- Risks/study notes: initialization depends on synchronous command/response exchanges with timeout fallback; the packet parser assumes 7-byte non-tilt protocol even though comments mention optional tilt bytes; model support is explicit and unsupported IDs fail connect.
