# Research: sources/bpf-next/drivers/dpll/Makefile

Source group: `group-001276-2ba960de1bc0`
Grouped report: `Docs/researches/groups/group-001276-2ba960de1bc0_research.md`

## `sources/bpf-next/drivers/dpll/Makefile`
Purpose: build recipe for the DPLL subsystem objects and vendor subdirectory.

Important symbols/configuration:
- `obj-$(CONFIG_DPLL) += dpll.o`
- `dpll-y += dpll_core.o dpll_netlink.o dpll_nl.o`
- `obj-$(CONFIG_ZL3073X) += zl3073x/`

Dependencies/integration:
- The core subsystem is linked as a composite `dpll.o` module/object from three translation units.
- Vendor driver build is independent and conditional on its own Kconfig symbol.

Risks:
- None in logic, but it establishes that `dpll_core.c` is only one third of the subsystem surface; netlink behavior depends on sibling files not shown here.

Study notes:
- Use this to scope the visible code: the public registration/refcount model in `dpll_core.c` is paired with netlink plumbing in the other two objects.
