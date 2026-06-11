# Research: sources/bpf-next/drivers/pci/hotplug/cpqphp_ctrl.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_ctrl.c`
- Purpose: Compaq hotplug event engine, interrupt decoding, pushbutton workflow, resource-list management, board add/remove/replacement logic, and low-level PCI configuration for inserted devices.
- Important symbols: `cpqhp_ctrl_intr()`; worker thread `event_thread()`; event decoders `handle_switch_change`, `handle_presence_change`, `handle_power_fault`; board workflows `board_added`, `board_replaced`, `remove_board`; exported `cpqhp_process_SI()` / `cpqhp_process_SS()` / `cpqhp_hardware_test()`.
- Resource management: implements list sort/combine and allocation/splitting helpers (`get_resource`, `get_io_resource`, `get_max_resource`, `do_*_bridge_resource_split`) used to assign bus/IO/memory windows manually.
- Integration role: this is the behavioral core of cpqphp. It consumes controller state from `cpqphp_core.c`, programs MMIO LEDs/power, mutates `pci_func`/resource graphs, and eventually calls into PCI config and Linux device instantiation helpers.
- Dependencies: shared globals and helpers from `cpqphp.h`, kernel thread/timer/waitqueue primitives, PCI config-space access, and other cpqphp resource/config helpers declared in the header.
- Risks: very large hand-rolled hotplug/resource allocator with intricate state transitions; many old-style assumptions about IRQ routing, bus speed switching, and bridge programming; event queue is fixed-size 10 entries with simple rollover; concurrency depends on `crit_sect`, waitqueues, and a single worker thread.
- Study notes: if researching correctness, focus first on `cpqhp_ctrl_intr()`, `cpqhp_process_SI/SS()`, and `configure_new_function()`. Those drive nearly all mutable state.
