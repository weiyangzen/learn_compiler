# Research: sources/bpf-next/drivers/cxl/core/ras_rch.c

Source group: `group-001254-176b1ceb718d`
Grouped report: `Docs/researches/groups/group-001254-176b1ceb718d_research.md`

## `sources/bpf-next/drivers/cxl/core/ras_rch.c`
- Purpose: RCH-specific AER handling for downstream ports whose error state is exposed through an RCRB-mapped AER capability instead of normal PCI config access.
- Important symbols/configuration: `cxl_dport_map_rch_aer()` maps AER registers from an RCRB-derived offset; `cxl_disable_rch_root_ints()` disables root-command interrupts; `cxl_handle_rdport_errors()` copies AER state, prints it with `pci_print_aer()`, then forwards to CXL RAS handlers.
- Dependencies: AER register layout, `cxl_rcrb_to_aer()` from `regs.c`, port lookup via `cxl_pci_find_port()`, and the generic RAS handlers in `ras.c`.
- Integration role: extends generic memdev RAS handling so RCH-attached devices can surface upstream downstream-port AER state before memdev RAS processing runs.
- Risks: assumes 32-bit MMIO reads are required and sufficient for the RCRB capability copy; interrupt-disabling comment explicitly notes uncertainty; severity classification depends on raw AER bit interpretation.
- Study notes: the main RCH sequence is map AER, clear / suppress root interrupts, snapshot AER, infer severity, then reuse normal CXL RAS tracing.
