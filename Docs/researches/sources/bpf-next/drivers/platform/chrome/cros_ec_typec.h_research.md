# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_typec.h

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_typec.h`
- Purpose: shared internal data structures for the Type-C driver.
- Important symbols: altmode enum `CROS_EC_ALTMODE_*`; `struct cros_typec_data` as controller-wide state with `ports[]`, notifier, work item, command-version/features; `struct cros_typec_port` as per-port state containing framework handles, mux state, PD identities, discovery buffers, altmode lists, and PDO capability objects.
- Dependencies/configuration: depends on Linux Type-C, USB PD, role-switch, mux, retimer, notifier, and EC protocol headers.
- Integration role: state contract used throughout `cros_ec_typec.c` and likely by related helper modules for altmodes/VDMs.
- Risks: arrays and flags assume `EC_USB_PD_MAX_PORTS` bounds and consistent `port_num` indexing; multiple nullable subobjects require disciplined teardown ordering.
- Study notes: this header makes the driver architecture clear: one controller object, many port objects, plus separate lists for partner altmodes and cable-plug altmodes.
