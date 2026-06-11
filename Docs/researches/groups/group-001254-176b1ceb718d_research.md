## `sources/bpf-next/drivers/cxl/core/port.c`
- Purpose: central CXL topology manager for `cxl_port`, `cxl_dport`, and decoder objects, plus the `cxl` bus registration and rescan/workqueue plumbing.
- Important symbols/configuration: `cxl_port_ida` and `cxl_root_buses` allocate global IDs / non-PCI root-bus mappings; `cxl_port_type`, `cxl_decoder_*_type`, and `cxl_bus_type` define device model identity; sysfs attribute groups expose decoder geometry, region hooks, DPA controls, and port status.
- Key flows: `devm_cxl_add_port()` / `devm_cxl_add_root()` create ports; `devm_cxl_add_dport()` and `devm_cxl_add_rch_dport()` add downstream ports; `devm_cxl_enumerate_ports()` walks ancestor topology for memdevs and builds missing intermediate ports; `cxl_*_decoder_alloc()` plus `cxl_decoder_add()` register decoders.
- Dependencies: Linux device core, xarray/ida, sysfs/debugfs, PCI helpers, CXL register setup from `regs.c`, region interfaces from `region.c`, and RAS helpers via `devm_cxl_dport_ras_setup()`.
- Integration role: this file is the glue between firmware/PCI-discovered topology and higher-level region / memdev drivers; it also computes path performance with `cxl_endpoint_get_perf_coordinates()`.
- Risks: heavy lifetime coupling to devres action ordering (`delete_switch_port()`, endpoint autoremove paths); multiple lock domains (`cxl_rwsem.region`, `cxl_rwsem.dpa`, per-device locks) make detach / re-enumeration race-prone; RCH and VH paths diverge in subtle ways; many sysfs writes mutate live decode state.
- Study notes: follow `devm_cxl_enumerate_ports()` for dynamic topology assembly, `cxl_port_attach_ep`/detach logic for endpoint lifetime, and `cxl_decoder_add_locked()` for the decoder registration boundary.

## `sources/bpf-next/drivers/cxl/core/ras.c`
- Purpose: common CXL RAS / AER handling for protocol errors, CPER-fed deferred work, and memdev / dport / port RAS register mapping.
- Important symbols/configuration: `cxl_cper_handle_prot_err()` classifies protocol errors as port-side or memdev-side; `cxl_handle_cor_ras()` and `cxl_handle_ras()` read, trace, and clear correctable / uncorrectable status; `cxl_error_detected()` and `cxl_cor_error_detected()` are PCI recovery hooks.
- Dependencies: PCI AER, CPER event queue helpers (`cxl_cper_*`), tracepoints from `trace.h`, and register mapping from `regs.c`.
- Integration role: translates hardware/firmware error records into CXL trace events and decides when a memdev driver should be detached or reset.
- Risks: behavior depends on `dev->driver` still being bound; status is masked by device-programmed masks, so misconfigured masks can hide faults; `cxl_error_detected()` may release the memdev driver on fatal or frozen conditions.
- Study notes: compare the two paths for error origin handling: CPER asynchronous reporting vs direct PCI error callbacks; `devm_cxl_dport_rch_ras_setup()` is the RCH-specific bridge into `ras_rch.c`.

## `sources/bpf-next/drivers/cxl/core/ras_rch.c`
- Purpose: RCH-specific AER handling for downstream ports whose error state is exposed through an RCRB-mapped AER capability instead of normal PCI config access.
- Important symbols/configuration: `cxl_dport_map_rch_aer()` maps AER registers from an RCRB-derived offset; `cxl_disable_rch_root_ints()` disables root-command interrupts; `cxl_handle_rdport_errors()` copies AER state, prints it with `pci_print_aer()`, then forwards to CXL RAS handlers.
- Dependencies: AER register layout, `cxl_rcrb_to_aer()` from `regs.c`, port lookup via `cxl_pci_find_port()`, and the generic RAS handlers in `ras.c`.
- Integration role: extends generic memdev RAS handling so RCH-attached devices can surface upstream downstream-port AER state before memdev RAS processing runs.
- Risks: assumes 32-bit MMIO reads are required and sufficient for the RCRB capability copy; interrupt-disabling comment explicitly notes uncertainty; severity classification depends on raw AER bit interpretation.
- Study notes: the main RCH sequence is map AER, clear / suppress root interrupts, snapshot AER, infer severity, then reuse normal CXL RAS tracing.

## `sources/bpf-next/drivers/cxl/core/region.c`
- Purpose: full CXL region lifecycle manager covering sysfs configuration, region assembly, decoder attachment, commit/reset sequencing, address translation, poison tooling, and region probing.
- Important symbols/configuration: `struct cxl_region_params` state is driven through `CXL_CONFIG_*`; sysfs attributes expose `uuid`, `commit`, interleave geometry, HPA resource, targets, performance coordinates, and lock state; `cxl_region_driver` binds committed regions to pmem/dax backends.
- Key flows: user-defined regions use `create_*_region`, set interleave + size, attach `targetN`, then `commit`; autodiscovery uses `cxl_add_to_region()` and `construct_region()`; `cxl_region_setup_targets()` programs switch/endpoint target lists; `cxl_region_decode_commit()` and `cxl_region_decode_reset()` drive hardware commit/rollback.
- Address translation: `cxl_calculate_dpa_offset()`, `cxl_calculate_position()`, `cxl_calculate_hpa_offset()`, `cxl_dpa_to_hpa()`, and `region_offset_to_dpa_result()` implement SPA/HPA/DPA conversion, including special handling for unaligned MOD3 interleaves and optional root translation callbacks.
- Dependencies: ports/decoders from `port.c`, memregion/resource APIs, node and memory-tier notifiers, poison mailbox helpers, debugfs, and pmem/dax bridge creation via `region_pmem.c` / `region_dax.c`.
- Integration role: this is the policy center for mapping endpoint DPA allocations into system-visible CXL regions and turning committed regions into downstream device instances.
- Risks: very stateful and lock-heavy (`cxl_rwsem.region` plus `cxl_rwsem.dpa`); autodiscovery temporarily exposes staged targets; ordering rules for decoder IDs and HPA monotonicity are strict; address translation has several edge cases around normalized addressing, MOD3 interleave, cache aliases, and root translation callbacks.
- Study notes: start with `cxl_region_attach()`, `cxl_port_attach_region()`, and `cxl_region_setup_targets()` for topology assembly, then read the translation helpers as a separate subsystem.

## `sources/bpf-next/drivers/cxl/core/region_dax.c`
- Purpose: creates the `cxl_dax_region` child device for committed RAM-mode CXL regions.
- Important symbols/configuration: `cxl_dax_region_type`, `to_cxl_dax_region()`, `cxl_dax_region_alloc()`, and `devm_cxl_add_dax_region()`.
- Dependencies: region commit state from `region.c`, base CXL sysfs attributes, Linux device core.
- Integration role: lightweight bridge object that snapshots the committed region HPA range and publishes it as `dax_region%d` under the CXL bus.
- Risks: allocation is only valid when the parent region is already `CXL_CONFIG_COMMIT`; this file itself does not validate RAM suitability beyond that state check.
- Study notes: this is intentionally thin compared with pmem; nearly all policy remains in `region.c`.

## `sources/bpf-next/drivers/cxl/core/region_pmem.c`
- Purpose: creates the `cxl_pmem_region` bridge between a committed PMEM-mode CXL region and the NVDIMM/bridge side of the stack.
- Important symbols/configuration: `cxl_pmem_region_type`, `is_cxl_pmem_region()`, `to_cxl_pmem_region()`, `cxl_pmem_region_alloc()`, and `devm_cxl_add_pmem_region()`.
- Dependencies: committed region state and target list from `region.c`, memdev endpoint decoders, and NVDIMM bridge lookup via `cxl_find_nvdimm_bridge()`.
- Integration role: snapshots per-target DPA mappings into `mapping[]`, pins each `cxl_memdev`, and registers a `pmem_region%d` child device tied to a `cxl_nvdimm_bridge`.
- Risks: lifetime is carefully synchronized with the bridge device lock and devm actions; bridge absence or bridge driver teardown aborts registration; mapping snapshot is taken under region read lock and assumes region config stability after commit.
- Study notes: the two cleanup helpers, `cxlr_pmem_unregister()` and `cxlr_release_nvdimm()`, are key to understanding how region and bridge lifetimes stay consistent.

## `sources/bpf-next/drivers/cxl/core/regs.c`
- Purpose: shared register-block discovery and mapping for CXL component, device, PMU, and RCRB-backed capabilities.
- Important symbols/configuration: `cxl_probe_component_regs()` and `cxl_probe_device_regs()` parse capability arrays; `cxl_find_regblock*()` parse PCI DVSEC register locator entries; `cxl_setup_regs()` maps a register block temporarily and probes it; `devm_cxl_iomap_block()` performs managed reservations/mappings.
- RCRB helpers: `cxl_rcrb_to_aer()`, `cxl_dport_map_rcd_linkcap()`, `__rcrb_to_component()`, and `cxl_rcd_component_reg_phys()` support RCH/RCD topologies.
- Dependencies: PCI config/DVSEC layout, MMIO mapping helpers, CXL capability definitions from included headers, PMU types, and consumers in `port.c` / `ras*.c`.
- Integration role: this is the low-level ABI/binary-tooling layer that turns spec-defined capability layouts into `cxl_register_map` metadata used elsewhere.
- Risks: many paths trust on-device capability headers and offsets; several helpers return `CXL_RESOURCE_NONE` on malformed windows, so callers must distinguish “not present” from “probe failed”; RCRB parsing uses raw MMIO over 4K windows.
- Study notes: read in this order: DVSEC locator parsing, component/device capability probing, then RCRB special cases.

## `sources/bpf-next/drivers/cxl/core/suspend.c`
- Purpose: minimal global activity counter for CXL memory activity.
- Important symbols/configuration: static `atomic_t mem_active`; exported `cxl_mem_active_inc()` / `cxl_mem_active_dec()` and query helper `cxl_mem_active()`.
- Dependencies: only Linux atomics and export machinery.
- Integration role: shared state bit for suspend/power-management decisions elsewhere in the subsystem.
- Risks: no saturation or underflow checks; correctness depends entirely on balanced caller increments/decrements.
- Study notes: this file is purely a shared counter, not a full suspend policy implementation.

## `sources/bpf-next/drivers/cxl/core/trace.c`
- Purpose: compilation unit that instantiates the tracepoints declared in `trace.h`.
- Important symbols/configuration: `#define CREATE_TRACE_POINTS` before including `"trace.h"`.
- Dependencies: `trace.h`, `core.h`, and the kernel tracepoint infrastructure.
- Integration role: separates tracepoint declaration from definition so the rest of the subsystem can call `trace_cxl_*()` hooks.
- Risks: none beyond normal tracepoint ABI stability concerns.
- Study notes: all interesting content is in `trace.h`; this file just emits the generated trace code.

## `sources/bpf-next/drivers/cxl/core/trace.h`
- Purpose: defines CXL trace events for RAS/AER, event logs, poison operations, and region-aware address reporting.
- Important symbols/configuration: event families include `cxl_port_aer_*`, `cxl_aer_*`, `cxl_overflow`, `cxl_generic_event`, `cxl_general_media`, `cxl_dram`, `cxl_memory_module`, `cxl_memory_sparing`, and `cxl_poison`; many `show_*` macros decode spec bitfields into readable trace strings.
- Dependencies: tracepoint API, PCI types, unaligned access helpers, CXL event structures from `cxl/event.h`-style headers, and region translation via `cxl_dpa_to_hpa()`.
- Integration role: provides the subsystem’s observability surface, especially for error triage and correlation between DPA, HPA, region UUID, and memdev identity.
- Risks: trace formatting embeds significant semantic decoding; bugs here can mislead operators even when raw data is correct; poison tracing depends on region translation succeeding and uses `ULLONG_MAX` as a sentinel for unresolved addresses.
- Study notes: the reusable `CXL_EVT_TP_*` macros are the main structure-sharing mechanism; `cxl_poison` is the most cross-subsystem event because it reaches into region translation logic.
