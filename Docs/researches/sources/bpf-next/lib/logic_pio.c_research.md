# Research: sources/bpf-next/lib/logic_pio.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/logic_pio.c`
- Purpose: manages logical PIO ranges and translates between firmware-node-relative hardware addresses and the global logical PIO namespace.
- Important symbols/configuration: `logic_pio_register_range()`, `logic_pio_unregister_range()`, `find_io_range_by_fwnode()`, `logic_pio_to_hwaddr()`, `logic_pio_trans_hwaddr()`, `logic_pio_trans_cpuaddr()`, and generated `logic_in*/out*` families under `CONFIG_INDIRECT_PIO && PCI_IOBASE`.
- Dependencies/integration: uses RCU-protected global range list, firmware nodes, MMIO-vs-indirect range flags, and host-provided ops callbacks for indirect access.
- Risks/study notes: duplicate registration by `fwnode` returns `-EEXIST` and is documented as success-like. Registration can mutate the caller’s `new_range->size` down to `SZ_64K` for MMIO windows, so callers must treat the structure as in/out state.
