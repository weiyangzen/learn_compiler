# Research: sources/bpf-next/drivers/input/apm-power.c

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/input/apm-power.c`
Purpose: tiny input handler that converts input power-key events into APM suspend requests.

Important symbols and configuration:
- `system_power_event()` only handles `KEY_SUSPEND`, calling `apm_queue_event(APM_USER_SUSPEND)`.
- `apmpower_event()` filters for key-down (`value == 1`) and `EV_PWR`.
- Standard input handler plumbing:
  - `apmpower_connect()` allocates/registers/opens an `input_handle`.
  - `apmpower_disconnect()` closes/unregisters/frees it.
  - `apmpower_ids` matches devices with `EV_PWR`.

Dependencies:
- Linux input core, APM emulation, PM headers.
- Runtime registration via `input_register_handler()` in `apmpower_init()`.

Integration role:
- Passive bridge module: it subscribes to input devices that emit power events and requests suspend through the legacy APM emulation layer.

Risks:
- Extremely narrow functionality: only `KEY_SUSPEND` is acted on; other power events are ignored.
- Depends on legacy APM emulation being present; otherwise the config option cannot be enabled.

Study notes:
- Good example of a minimal `input_handler`.
- The driver has no state beyond per-device `input_handle`, so lifecycle is straightforward.
