# Research: sources/bpf-next/drivers/dpll/dpll_core.h

Source group: `group-001276-2ba960de1bc0`
Grouped report: `Docs/researches/groups/group-001276-2ba960de1bc0_research.md`

## `sources/bpf-next/drivers/dpll/dpll_core.h`
Purpose: internal header for the DPLL core, defining the private object layouts and helper prototypes shared across DPLL core/netlink code.

Important symbols/configuration:
- `DPLL_REGISTERED` aliases `XA_MARK_1`, matching mark checks in `dpll_core.c`.
- `struct dpll_device` stores subsystem ID, driver-provided index, clock identity, module owner, pin refs, refcount, tracker directory, and registration list.
- `struct dpll_pin` stores subsystem ID, pin index, clock identity, optional fwnode, cross-reference xarrays, copied properties, refcount, tracker directory, and `rcu_head`.
- `struct dpll_pin_ref` is the generic cross-reference node used for both dpll and pin relationships.
- Exposes helper accessors for owner private data and ops lookup, lookup-by-ID, notifier entry points, and shared globals.

Dependencies/integration:
- Pulls in public UAPI-ish/kernel API from `<linux/dpll.h>`, ref tracking, xarray-backed netlink constants from `dpll_nl.h`, and list/refcount infrastructure.
- This is not a standalone public header; it clearly serves internal subsystem code.

Risks:
- Field ownership/lifetime is nontrivial because many pointers are protected by `dpll_lock` and some pin teardown is RCU-delayed.
- The header documents structure purpose but not locking rules beyond what the `.c` file enforces.

Study notes:
- Read this first to map object fields before diving into `dpll_core.c`; especially useful for understanding what each xarray in `dpll_pin` and `dpll_device` represents.
