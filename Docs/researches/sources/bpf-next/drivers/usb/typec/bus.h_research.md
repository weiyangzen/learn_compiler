# Research: sources/bpf-next/drivers/usb/typec/bus.h

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/bus.h`
- Purpose: private header for the Type-C altmode bus implementation.
- Important symbols/configuration: `struct altmode` wraps public `struct typec_altmode` with internal bus/class state: mux/retimer handles, supported roles, sysfs group storage, and relationship pointers to partner and cable-plug altmodes.
- Dependencies/integration: included by `bus.c` and `class.c`; `to_altmode()` is the key cast used throughout the stack.
- Risks: `plug[2]` hardcodes two cable-plug slots, matching current SOP’/SOP’’ assumptions.
- Study notes: this wrapper explains how public altmode objects acquire internal linkage and switch programming context.
