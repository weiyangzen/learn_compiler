## `sources/bpf-next/drivers/pci/pcie/aer.c`
- Core PCIe AER service driver: initializes per-device AER state, enables reporting/ECRC, owns Root Port/RCEC AER IRQ handling, logs errors, exposes sysfs stats/ratelimits, and drives recovery via `pcie_do_recovery()`.
- Key symbols: `struct aer_info` stores per-device/rootport counters and ratelimit state; `struct aer_rpc` holds Root Port context and a FIFO of `aer_err_source`; exported helpers include `pcie_aer_is_native()`, `pci_aer_clear_*()`, `pci_print_aer()`, `aer_recover_queue()`.
- Configuration paths are heavily compile-time gated: `CONFIG_PCIE_ECRC`, `CONFIG_ACPI_APEI_PCIEAER`, `CONFIG_CXL_RAS`; runtime ownership is controlled by `pcie_ports_native`, host bridge `native_aer`, and global `pcie_aer_disable`.
- Integration/risk notes: the hard IRQ only snapshots Root Status/Error Source into a KFIFO, while the threaded IRQ resolves devices, logs, and recovers; correctness depends on PCIe config-space semantics, proper status clearing, and matching Root Port vs RCEC walks. Study the error-source discovery flow (`aer_irq()` -> `aer_isr()` -> `find_source_device()` -> `aer_process_err_devices()`) first.

## `sources/bpf-next/drivers/pci/pcie/aer_cxl_rch.c`
- CXL-specific bridge between generic AER and RCH/CXL.mem error handling. It detects when RCEC internal errors really represent downstream CXL protocol errors and forwards them into device driver error callbacks.
- Key symbols: `is_cxl_mem_dev()` restricts handling to Device 0 Function 0 with `PCI_CLASS_MEMORY_CXL`; `cxl_rch_handle_error()` walks RCiEPs behind an RCEC on internal AER errors; `cxl_rch_enable_rcec()` unmasks RCEC internal-error bits only when CXL-capable endpoints exist.
- Dependencies: relies on AER-native ownership, `pcie_walk_rcec()`, `is_aer_internal_error()`, and driver `err_handler` callbacks. It is compiled only with `CONFIG_CXL_RAS` via stubs in `portdrv.h`.
- Risk/study notes: logic is intentionally narrow and spec-driven; if class/devfn assumptions do not match hardware presentation, errors will not be routed to CXL.mem drivers.

## `sources/bpf-next/drivers/pci/pcie/aer_inject.c`
- Software AER injector for testing error paths without hardware faults. It intercepts PCI config reads/writes by swapping `pci_bus->ops`, simulates AER capability registers, and forces an interrupt into the live AER service.
- Key symbols: userspace ABI is `struct aer_error_inj` written to miscdevice `aer_inject`; in-kernel state is tracked in `struct aer_error` and `einjected`; `aer_inject()` populates endpoint and Root Port/RCEC error state and calls `irq_inject_interrupt()`.
- Dependencies/integration: depends on active AER service device discovery via `pcie_port_find_device(..., PCIE_PORT_SERVICE_AER)`, live `get_service_data()`, and shared `inject_lock` over both simulated errors and saved `pci_ops`.
- Risk/study notes: this code is concurrency-sensitive because it temporarily virtualizes config-space access. The `aer_mask_override` path is worth close inspection: `cor_mask &= !(einj->cor_status)` / `uncor_mask &= !(einj->uncor_status)` looks logically suspicious because it uses logical-not, not a bit mask complement.

## `sources/bpf-next/drivers/pci/pcie/aspm.c`
- Main ASPM/L1SS/LTR policy engine. Outside `CONFIG_PCIEASPM` it still saves/restores LTR and L1SS state; under `CONFIG_PCIEASPM` it builds a link-state graph, computes safe capabilities from latency and topology, exposes sysfs controls, and programs Link/L1SS registers.
- Key symbols: `struct pcie_link_state` is the central model for per-link support/default/capable/enabled state; policy is controlled by boot/module parameters (`pcie_aspm=off|force`, `pcie_aspm.policy=`); major flows are `pcie_aspm_init_link_state()`, `pcie_config_aspm_link()`, `pci_{enable,disable}_link_state*()`, and L1SS save/restore helpers.
- Dependencies: uses `pci_bus_sem` plus `aspm_lock` for hierarchy-wide updates, common-clock retraining (`pcie_retrain_link()`), LTR enablement, power-state checks, and per-device saved PCI capability buffers.
- Risk/study notes: this file is ordering-sensitive. It explicitly disables ASPM L1 before touching L1 substate registers, preserves upstream/downstream sequencing rules, and assumes latency encodings/spec rules are followed by hardware. Best study path is `pcie_aspm_cap_init()` -> `pcie_aspm_check_latency()` -> `pcie_config_aspm_link()`.

## `sources/bpf-next/drivers/pci/pcie/bwctrl.c`
- PCIe bandwidth controller service: handles Link Bandwidth Management/Autonomous Bandwidth interrupts, refreshes cached link speed, and provides controlled Target Link Speed changes for ports.
- Key symbols: `struct pcie_bwctrl_data` contains a per-port speed-change mutex and optional thermal cooling device; `pcie_set_target_speed()` is the public speed-change entry; `pcie_bwnotif_probe()/irq()/remove()` implement the service driver.
- Dependencies/integration: hooked into port service `PCIE_PORT_SERVICE_BWCTRL`; uses `pcie_update_link_speed()`, `pcie_retrain_link()`, `supported_speeds`, and a global RW semaphore to prevent teardown during speed changes.
- Risk/study notes: requested speed is filtered through both port and first downstream device capabilities, so callers may receive `-EAGAIN` even after a successful retrain if the exact requested speed was not achieved.

## `sources/bpf-next/drivers/pci/pcie/dpc.c`
- Downstream Port Containment service driver. It enables DPC, handles DPC interrupts in a threaded path, logs containment causes including RP PIO logs, coordinates with hotplug/EDR, and resets the link for recovery.
- Key symbols: `dpc_reset_link()` is the reset callback used by recovery; `dpc_process_error()` decodes trigger reasons; `pci_dpc_recovered()` exposes hotplug synchronization; `pci_dpc_init()` caches RP extension/log sizing.
- Dependencies: requires native AER or explicit `pcie_ports_dpc_native`; interacts with AER helpers (`aer_print_error()`, `pci_aer_raw_clear_status()`), recovery core (`pcie_do_recovery()`), and TLP log utilities.
- Risk/study notes: special handling for surprise removal avoids treating async hot-unplug side effects as recoverable DPC faults. Timeouts around `RP_BUSY`, link inactive waits, and secondary-bus bringup are central failure points.

## `sources/bpf-next/drivers/pci/pcie/edr.c`
- ACPI EDR glue for firmware-signaled disconnect recovery. It registers an ACPI notify handler, optionally enables firmware DPC support through `_DSM`, locates the actual DPC port, runs Linux recovery, and reports success/failure back via `_OST`.
- Key symbols: `acpi_enable_dpc()`, `acpi_dpc_port_get()`, `acpi_send_edr_status()`, and the main notifier `edr_handle_event()`.
- Dependencies/integration: depends on ACPI companion objects, PCI firmware `_DSM`/`_OST` methods, DPC capability presence, and reuses `dpc_process_error()`, `dpc_reset_link()`, and `pcie_do_recovery()`.
- Risk/study notes: firmware contract handling is defensive because `_DSM` may be absent, return wrong types, or fail locate-port requests. Recovery is always run on the frozen path because the link is already down.

## `sources/bpf-next/drivers/pci/pcie/err.c`
- Shared PCIe error recovery core used by AER/DPC/EDR. It broadcasts `pci_error_handlers` callbacks across the affected subtree, manages runtime-PM references, handles state transitions, requests resets when needed, and finishes with resume or permanent failure.
- Key symbols: `merge_result()` combines driver votes; `report_error_detected()/mmio_enabled()/slot_reset()/resume()` wrap callback sequencing; `pcie_do_recovery()` is the public orchestrator.
- Dependencies/integration: walks either a bridge subtree or a single RCEC/RCiEP via `pci_walk_bridge()`, calls platform/port reset callback supplied by the caller, and clears AER state only when native ownership exists.
- Risk/study notes: one non-bridge child lacking `error_detected` forces `PCI_ERS_RESULT_NO_AER_DRIVER`, which suppresses further recovery callbacks for the subtree. Study the bridge-selection rules carefully because recovery scope depends on where the error was detected.

## `sources/bpf-next/drivers/pci/pcie/pme.c`
- Native PCIe PME service for Root Ports/RCECs. It enables Root PME interrupts, resolves the Requester ID back to the originating device or subordinate PCI bridge, and triggers wake/resume handling.
- Key symbols: boot param `pcie_pme=nomsi` flips `pcie_pme_msi_disabled`; per-service state lives in `struct pcie_pme_service_data`; main execution path is `pcie_pme_irq()` -> scheduled `pcie_pme_work_fn()` -> `pcie_pme_handle_request()`.
- Dependencies/integration: registered as `PCIE_PORT_SERVICE_PME` by the port bus, shares vectors with hotplug/BWCTRL when MSI/MSI-X is used, and relies on `pci_check_pme_status()`, `pm_request_resume()`, and RCEC walks for wake-capable marking.
- Risk/study notes: Requester ID decoding is messy for non-PCIe devices behind PCIe-to-PCI bridges, so the code has several fallback scans and may log “Spurious native interrupt!” when it cannot validate the source.

## `sources/bpf-next/drivers/pci/pcie/portdrv.c`
- Central PCIe Port Bus driver. It discovers which native services a port can host, allocates IRQ vectors, creates one child `struct pcie_device` per service, dispatches PM callbacks to service drivers, and registers the top-level `pcieport` PCI driver.
- Key symbols: `get_port_device_capability()`, `pcie_init_service_irqs()`, `pcie_port_device_register()`, `pcie_port_find_device()`, and service registration helpers `pcie_port_service_register()/unregister()`. Boot flags are `pcie_ports=compat|native|dpc-native`.
- Dependencies/integration: glues together PME/AER/DPC/BWCTRL/HP service drivers, uses interrupt message numbers from PCIe/AER/DPC capabilities, and manages shared MSI/MSI-X vectors where the spec allows.
- Risk/study notes: service availability depends on both device capability bits and platform ownership (`native_*` flags/_OSC results). Shared-vector assignment means PME, hotplug, and bandwidth notification are intentionally multiplexed.

## `sources/bpf-next/drivers/pci/pcie/portdrv.h`
- Internal contract header for the port bus. It defines service bit assignments, `struct pcie_device`, `struct pcie_port_service_driver`, and config-gated prototypes/stubs for each service.
- Important symbols/configuration: `PCIE_PORT_SERVICE_*` masks and shifts are the service ABI inside this directory; `set_service_data()/get_service_data()` provide generic per-service private storage; compile-time stubs hide unavailable subsystems behind `CONFIG_PCIEAER`, `CONFIG_PCIE_PME`, `CONFIG_PCIE_DPC`, and `CONFIG_CXL_RAS`.
- Integration role: every port service driver includes this header, and `portdrv.c` uses its structures for child-device creation, bus matching, and PM dispatch.
- Study notes: this is the smallest file but the best entry point for understanding how service drivers plug into the shared PCIe port bus model.

## `sources/bpf-next/drivers/pci/pcie/ptm.c`
- PCIe Precision Time Measurement support: discovers PTM capabilities, persists PTM control state across suspend, recursively enables/disables PTM along the upstream path, and optionally exposes PTM context hooks through debugfs.
- Key symbols: `pci_ptm_init()`, `pci_enable_ptm()`, `pci_disable_ptm()`, `pci_suspend_ptm()/pci_resume_ptm()`, plus debugfs helpers `pcie_ptm_create_debugfs()` / `pcie_ptm_destroy_debugfs()`.
- Dependencies: relies on PTM extended capability fields, upstream PTM-capable bridge discovery via `pci_upstream_ptm()`, atomic reference counting in `dev->ptm_enable_cnt`, and caller-provided `struct pcie_ptm_ops` for debugfs.
- Risk/study notes: PTM enablement is path-dependent, not local; a non-root device cannot enable PTM unless every upstream hop needed for PTM message routing is already PTM-capable and enabled.

## `sources/bpf-next/drivers/pci/pcie/rcec.c`
- RCEC association utility code. It parses the RCEC extended capability, records bitmap/bus-range association data, links matching RCiEP devices back to their RCEC, and offers a walker over associated RCiEPs.
- Key symbols: `pci_rcec_init()/exit()` allocate and free `dev->rcec_ea`; `pcie_link_rcec()` populates `rciep->rcec`; `pcie_walk_rcec()` executes a callback over associated RCiEPs.
- Dependencies/integration: used by port probing and by PME/AER/CXL code that need RCEC-specific traversal instead of subordinate-bus walking.
- Risk/study notes: association logic is split between same-bus bitmap matching and bus-range scans; if `rcec_ea` is absent, all higher-level RCEC flows become no-ops.

## `sources/bpf-next/drivers/pci/pcie/tlp.c`
- Shared TLP log helper library for AER and DPC. It computes effective log length, reads header/prefix log DWs from config space, and formats them for printk.
- Key symbols: `aer_tlp_log_len()`, `dpc_tlp_log_len()`, `pcie_read_tlp_log()`, and `pcie_print_tlp_log()`.
- Dependencies/integration: AER (`aer.c`) and DPC (`dpc.c`) call into this file after deciding whether a TLP header should be considered valid; it uses `struct pcie_tlp_log` from common PCIe headers.
- Risk/study notes: non-Flit mode currently hard-codes `header_len = 4` after reading, so detailed interpretation beyond standard header DWs is intentionally deferred.
