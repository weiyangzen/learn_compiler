# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_rxtx.h

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_rxtx.h`
- Purpose: minimal external interface for the Prestera RX/TX subsystem.
- Important symbols: switch lifecycle APIs (`prestera_rxtx_switch_init/fini`), per-port init (`prestera_rxtx_port_init`), and TX entry (`prestera_rxtx_xmit`).
- Dependencies: only forward declarations for `prestera_switch`, `prestera_port`, and kernel `netdev_tx_t`.
- Integration role: separates datapath implementation from the rest of the driver and exposes only the entry points other modules need.
- Risks: no visible capability/configuration surface here; all tuning is hardcoded in the `.c` file.
- Study notes: absence of any per-port teardown API implies port-level RX/TX state is lightweight and switch-scoped resources dominate.
