# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/port_hidden.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/port_hidden.c`
- **Purpose:** Accessor layer for undocumented “hidden” port registers used by errata workarounds and debug features.
- **Key symbols:** `mv88e6xxx_port_hidden_write/read()` use reserved register `0x1a` via fixed control/data pseudo-ports; `mv88e6xxx_port_hidden_wait()` polls the busy bit with `mv88e6xxx_port_wait_bit()`.
- **Dependencies/integration:** Uses normal port register accessors from `port.c` and register definitions from `port.h`; currently consumed by logic such as `mv88e6341_port_set_cmode_writable()`.
- **Risks:** Hidden register addressing is manual (`block`, `port`, `reg` packed into control word) and undocumented; misuse can break errata-sensitive hardware state.
- **Study notes:** Small but important: it is the only visible path to reserved register space, so any future errata handling will likely build on this pattern.
