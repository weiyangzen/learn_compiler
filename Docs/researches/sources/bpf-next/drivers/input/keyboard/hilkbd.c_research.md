# Research: sources/bpf-next/drivers/input/keyboard/hilkbd.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/hilkbd.c`
- Purpose: minimal HP HIL keyboard driver for HP300 and some HP700/PA-RISC systems; converts HIL bus packets into Linux input key events.
- Important symbols/config: platform split via `CONFIG_PARISC` vs `CONFIG_HP300`; raw MMIO helpers (`hil_busy`, `hil_status`, `hil_command`, `hil_read_data`); single global `hil_dev`; key translation through `HIL_KEYCODES_SET1`; init path `hil_keyb_init()`, IRQ path `hil_interrupt()`, packet assembly in `handle_status()`/`handle_data()`.
- Dependencies/integration: hooks into Linux input core and legacy platform discovery (`parisc_driver` or direct HP300 init); uses IRQ-driven HIL transport plus busy-wait command writes; exposes `BUS_HIL` device metadata.
- Risks/study notes: global singleton means only one keyboard; `wait_event_interruptible_timeout()` waits on a stack-local waitqueue but no explicit wake-up is visible here, so correctness depends on kernel wait condition recheck rather than wake events; ring buffer pointer wraps with `& 15`, so malformed packets could overwrite earlier bytes.
