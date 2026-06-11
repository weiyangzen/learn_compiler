# Research: sources/bpf-next/arch/powerpc/kernel/eeh_pe.c

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/eeh_pe.c`
- Purpose: owns the EEH PE hierarchy, PE/device membership, PE state transitions, wait/retry logic, BAR restoration, and PE-to-bus/location lookup.
- Important symbols: allocation/setup via `eeh_set_pe_aux_size()`, `eeh_pe_alloc()`, `eeh_phb_pe_create()`; traversal/search via `eeh_pe_next()`, `eeh_pe_traverse()`, `eeh_pe_dev_traverse()`, `eeh_pe_get()`; topology mutation via `eeh_pe_tree_insert()`/`eeh_pe_tree_remove()`; state helpers `eeh_pe_state_mark()`, `eeh_pe_mark_isolated()`, `eeh_pe_state_clear()`, `eeh_pe_dev_mode_mark()`.
- Configuration/dependencies: depends on `eeh_ops` for PE state/config access, PCI/OF device-tree helpers, and saved `edev->config_space` layout for bridge/device BAR restore.
- Integration role: this is the shared EEH topology/state layer used by recovery, event handling, config restore, sysfs/debug, and bus/location reporting.
- Risks: PE deletion is deferred with `EEH_PE_INVALID` while recovery is in progress, so tree mutation rules are subtle; `eeh_wait_state()` clamps firmware-provided waits but still trusts retry semantics; `eeh_pe_bus_get_nolock()` is only safe when caller already controls PCI topology access; BAR restore logic is ABI-sensitive and uses raw config dword indexes and byte-swapping macros.
- Study notes: PHB PEs are root nodes in `eeh_phb_pe`; passed-through PEs can be excluded from state clears; bridge restore explicitly re-enables memory/master and checks PCIe link readiness.
