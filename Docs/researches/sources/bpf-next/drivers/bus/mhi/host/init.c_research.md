# Research: sources/bpf-next/drivers/bus/mhi/host/init.c

Source group: `group-001078-1bae7b28f568`
Grouped report: `Docs/researches/groups/group-001078-1bae7b28f568_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/init.c`
- Purpose: host-side MHI controller bring-up/teardown, bus registration, device creation, sysfs exposure, ring/context allocation, IRQ setup, and controller/driver registration entry points.
- Important symbols: `mhi_register_controller()` validates controller callbacks/resources, parses `mhi_controller_config`, allocates command/event/channel structures, registers the controller device on `mhi_bus_type`, and creates debugfs/sysfs hooks. `mhi_prepare_for_power_up()` allocates DMA-backed contexts and resolves `BHI/BHIE` windows before power-up. `mhi_init_mmio()` programs context base registers, doorbell offsets, and event-ring counts into controller MMIO.
- Configuration parsing: `parse_ch_cfg()` materializes `mhi_channel_config` into `struct mhi_chan`; `parse_ev_cfg()` builds `struct mhi_event` and wires doorbell mode handlers plus event processors; `parse_config()` sets timeouts, bounce-buffer policy, MTU, and DB access policy (`M0` always, optionally `M2`).
- Dependencies: relies on `internal.h` types/macros, controller-provided register access/runtime PM hooks, Linux DMA APIs for coherent rings, IRQ core, sysfs/device core, and downstream helpers such as `mhi_pm_st_worker`, `mhi_process_*_event_ring`, `mhi_alloc_bhie_table`, `mhi_rddm_prepare`, and debugfs helpers.
- Integration role: this is the construction layer between transport-specific controllers such as `pci_generic.c` and the generic MHI runtime in `main.c`/`pm.c`; it turns transport-supplied config plus callbacks into a registered Linux bus/controller hierarchy.
- Risks: many flows depend on partial-allocation unwind correctness; offload channels/events bypass parts of the generic allocation path and must be consistent with client ownership; `mhi_init_mmio()` defensively bounds register offsets, which suggests malformed device state/config can otherwise corrupt MMIO programming.
- Study notes: pay attention to the distinction between controller device vs channel devices in `mhi_alloc_device()`/`mhi_release_device()`, and to how channel/event context pointers (`db_addr`, `ctxt_wp`) are prepared here and later consumed by the fast path in `main.c`.
