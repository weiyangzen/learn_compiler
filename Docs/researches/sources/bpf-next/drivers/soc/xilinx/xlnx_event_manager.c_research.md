# Research: sources/bpf-next/drivers/soc/xilinx/xlnx_event_manager.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/xilinx/xlnx_event_manager.c`
- Purpose: firmware-backed event dispatcher for Xilinx platforms, mapping SGI-delivered PM callbacks into registered kernel callback lists keyed by callback type or `(node_id,event)` pairs.
- Important symbols: `xlnx_register_event()/xlnx_unregister_event()`, `registered_event_data`, `agent_cb`, `xlnx_event_handler()`, `xlnx_event_init_sgi()`, hash table `reg_driver_map`.
- Dependencies/integration: depends on ZynqMP/Versal PM firmware APIs (`zynqmp_pm_*`), SGI registration over TF-A, percpu IRQ setup, CPU hotplug, and exported firmware-facing callback ABI from `linux/firmware/xlnx-event-manager.h`.
- Risks: callback registration/removal and IRQ dispatch all mutate/read the global hash table with no visible locking; error-event masks are expanded into per-bit registrations, so caller semantics differ by node type; behavior is tightly coupled to firmware feature/version support.
- Study notes: notify callbacks are re-registered with firmware after each event, and “suspend” callbacks are handled as a distinct callback type rather than a node/event pair.
