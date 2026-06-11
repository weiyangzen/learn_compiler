# Research: sources/bpf-next/drivers/usb/dwc3/debugfs.c

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/debugfs.c`
- Purpose: exposes debugfs interfaces for reg dumps, mode switching, test mode, link state, LSP debug mux output, and per-endpoint FIFO/TRB/debug info.
- Important symbols/config: `dwc3_regs[]` static register inventory, `dwc3_debugfs_init/exit`, `dwc3_debugfs_create_endpoint_dir`, files `regdump`, `lsp_dump`, `mode`, `testmode`, `link_state`, and per-endpoint files like `trb_ring`, `tx_fifo_size`, `GDBGEPINFO`.
- Dependencies: debugfs/seq_file APIs, PM runtime, `dwc3_core_fifo_space`, gadget helpers such as `dwc3_gadget_set_test_mode` and `dwc3_gadget_set_link_state`, plus lock-protected MMIO reads.
- Integration role: strictly observability/control surface layered on top of core state; it can also trigger role switches in OTG mode via `dwc3_set_mode`, making it an active debug interface rather than read-only diagnostics.
- Risks: debugfs writes allow runtime mode/test-state manipulation, so misuse can destabilize the controller; large static register table assumes register space layout from `core.h`; many reads require the device to be runtime-resumed and lock-held, so PM/locking bugs show up here quickly.
- Study notes: the per-endpoint views are a good map of what the driver considers important runtime internals: FIFO occupancy, request queues, TRB ring contents, and endpoint debug registers.
