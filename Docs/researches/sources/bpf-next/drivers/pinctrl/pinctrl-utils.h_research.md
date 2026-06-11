# Research: sources/bpf-next/drivers/pinctrl/pinctrl-utils.h

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-utils.h`
- Purpose: public local header for the dynamic pinctrl map/config helpers implemented in `pinctrl-utils.c`.
- Important symbols: prototypes for reserve/add/free helpers and forward declarations for `struct pinctrl_dev` / `struct pinctrl_map`.
- Dependencies: includes `<linux/pinctrl/machine.h>` for `enum pinctrl_map_type`.
- Integration role: lightweight contract reused by several pinctrl drivers in this directory.
- Risks: none in isolation; correctness depends on caller using matching allocation/free lifecycle.
- Study notes: narrow API surface indicates these helpers are intended as convenience glue, not a full subsystem abstraction.
