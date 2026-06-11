# Research: sources/bpf-next/drivers/usb/typec/bus.c

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/bus.c`
- Purpose: implements the `typec` bus for alternate mode devices and exports the core cross-device altmode operations (`notify`, `enter`, `exit`, `attention`, VDM helpers, cable-plug variants).
- Important symbols/configuration: `typec_altmode_notify()` first programs mux/retimer state on the relevant port altmode, then forwards to partner driver callbacks; `typec_altmode_enter()`/`exit()` always force `TYPEC_STATE_SAFE` before delegating. `typec_bus` defines bus matching, uevents, probe/remove hooks, and a small sysfs attribute set.
- Dependencies/integration: built on `struct altmode` from `bus.h`, and on mux/retimer helpers from `mux.h` and `retimer.h`. Matching only binds partner altmodes against `typec_altmode_driver.id_table` by SVID.
- Risks: ownership rules depend on correct `partner` wiring from the class layer; many APIs return `0` on null input and `-ENODEV` on missing partners, so callers need to distinguish “no-op” from real success. `typec_remove()` forcibly returns the hardware to safe state if an altmode remains active.
- Study notes: this file is the API bridge between generic altmode drivers and lower-level port drivers. Read it together with `class.c`, which creates/binds the underlying altmode devices.
