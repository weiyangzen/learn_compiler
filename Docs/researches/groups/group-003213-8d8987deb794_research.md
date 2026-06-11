## `sources/bpf-next/drivers/scsi/ips.h`
- Purpose: legacy ServeRAID/Adaptec IPS driver master header. It defines the controller register map, opcodes, device IDs, firmware/version constants, wire-format command/status structs, DMA-facing S/G layouts, host/SCB runtime structs, and passthrough ABI.
- Important symbols/configuration: `IPS_IS_*`/`IPS_USE_*` macros select hardware behavior by PCI device/revision; register offsets like `IPS_REG_*` and bits like `IPS_BIT_*` drive MMIO/PIO programming; command opcodes `IPS_CMD_*` encode firmware requests; `IPS_MAX_*` constants size queues, commands, drives, targets, and buffers; `IPS_VER_*` and `IPS_DEFINE_COMPAT_TABLE()` embed build/version compatibility metadata.
- Data/ABI surface: `IPS_HOST_COMMAND` unions multiple firmware command layouts; `IPS_STATUS`, `IPS_ADAPTER`, `IPS_ENQ`, `IPS_CONF`, `IPS_NVRAM_P5`, `IPS_VERSION_DATA` model controller-owned/shared memory; `ips_passthru_t` and ioctl constants expose user/kernel passthrough format; `ips_ha_t` and `ips_scb_t` are the core in-kernel host/request objects.
- Dependencies/integration: depends on Linux SCSI, PCI, DMA, and MMIO types (`struct scsi_cmnd`, `struct pci_dev`, `dma_addr_t`, `__iomem`). Function pointers in `ips_hw_func_t` abstract per-adapter backends, while `ips_ha_t` aggregates buffers and state for the rest of the driver.
- Risks: many structs appear firmware-packed but are not marked `__packed`, so layout assumptions are architecture/compiler sensitive; several 32-bit DMA/address fields (`uint32_t sg_addr`, `buffer_addr`, `scb_busaddr`) coexist with newer 64-bit DMA usage and compatibility comments; heavy macro logic and old compatibility shims (`min`, `__iomem`) suggest long-lived portability baggage.
- Study notes: treat this file as the IPS hardware/firmware contract. When tracing behavior, start from `ips_ha_t`, `ips_scb_t`, `IPS_HOST_COMMAND`, and the `IPS_CMD_*`/`IPS_REG_*` definitions.

## `sources/bpf-next/drivers/scsi/isci/Makefile`
- Purpose: kbuild manifest for the Intel C600 `isci` SAS controller driver.
- Important symbols/configuration: `obj-$(CONFIG_SCSI_ISCI) += isci.o` gates the driver on kernel config; `isci-objs := ...` lists the objects linked into the single `isci.o` composite.
- Dependencies/integration: build order shows the module is split across controller init/startup (`init.o`, `host.o`), PHY/port/device/request logic, remote node management, unsolicited frame handling, and option ROM probing.
- Risks: trailing backslash after `port_config.o` means the snippet is incomplete or relies on a following line outside the prompt; analysis should not assume the final object list ends here.
- Study notes: use this file to bound the subsystem. `host.o`, `phy.o`, `port.o`, `remote_device.o`, and `request.o` are the main runtime paths.

## `sources/bpf-next/drivers/scsi/isci/host.c`
- Purpose: controller-level implementation for `isci`: state machine helpers, interrupt handlers, completion-queue processing, start/stop/reset flows, DMA setup, power-control sequencing, AFE programming, tag allocation, and request submission/completion orchestration.
- Important symbols/configuration: `sci_init_sm()` / `sci_change_state()` implement the generic state machine engine; `sci_controller_*` functions own controller lifecycle; ISR entrypoints are `isci_msix_isr`, `isci_intx_isr`, `isci_error_isr`; completion routing decodes `SCU_COMPLETION_TYPE_*` into task/SDMA/UFI/event handlers; DMA setup uses `dmam_alloc_coherent()` for completion queue, task contexts, remote node contexts, UF buffers, and per-request structs.
- Dependencies: tightly coupled to `host.h`, `isci.h`, register definitions, remote-device/request/phy/port code, libsas task objects, and OEM/option-ROM structures from `probe_roms.h`. Hardware programming uses `smu_registers` and `scu_registers` heavily.
- Integration role: this is the driver’s control plane. `init.c` allocates the host and calls `isci_host_init()`/`isci_host_start()`, while PHY/port/device code calls back into helpers here for link events, remote-node allocation, tag management, and power-control arbitration.
- Risks:
  - Concurrency is subtle: completion processing, timers, and link/device events rely on `scic_lock`, tasklets, and waitqueues; missing lock discipline elsewhere would be high-risk.
  - State sensitivity is strict: many operations reject anything outside `SCIC_READY`/expected states; error paths often just log and transition to `SCIC_FAILED`.
  - Hardware workarounds are embedded in comments and magic writes (`interrupt_mask` toggling, AFE sequences, CQ cycle handling), so regressions are easy if refactored casually.
  - `sci_controller_complete_io()` explicitly returns failure for `SCIC_STOPPING`, indicating unfinished stop-path behavior in this file.
- Study notes: read in this order: state machine table, `isci_host_init()`, `sci_controller_initialize()`, `sci_controller_start()`, ISR/completion path, then tag/remote-node helpers. The dynamic interrupt-coalescing write in `isci_host_completion_routine()` depends on outstanding TCI count minus dummy port workarounds.

## `sources/bpf-next/drivers/scsi/isci/host.h`
- Purpose: public/private controller header for `isci`, defining the main `struct isci_host`, controller states, power-control and port-agent support structs, tag macros, wait helpers, controller/IO APIs, and PCI/controller utility inlines.
- Important symbols/configuration: `struct isci_host` aggregates controller state machine, timers, OEM/user parameters, hardware tables, DMA addresses, PHY/port arrays, libsas host embedding, IRQ/tasklet/waitqueue/lock state, and request/device tables; `enum sci_controller_states` defines lifecycle from `SCIC_INITIAL` through `SCIC_FAILED`; tag helpers `ISCI_TAG`, `ISCI_TAG_SEQ`, `ISCI_TAG_TCI` define the hardware/software IO tag format.
- Dependencies: includes libsas headers and local headers for devices, PHYs, remote-node tables, unsolicited frame handling, registers, and option ROM parsing. Many declarations are consumed by `host.c`, `init.c`, `phy.c`, and likely other driver units not shown.
- Integration role: central type contract across the whole `isci` subtree. Anything manipulating controller, PHY, or device state depends on this file’s struct layouts and helper declarations.
- Risks: `device_table` and `reqs` are fixed-size arrays keyed by hardware indices, so bounds and lifecycle discipline matter; `invalid_phy_mask` is a `u8` with a comment suggesting future bitops conversion, hinting at legacy/non-atomic handling; several helpers assume stable pointer topology, e.g. `dev_to_ihost()`, `idev_to_ihost()`.
- Study notes: use this file as the map of subsystem ownership. The most useful anchors are `struct isci_host`, `struct sci_power_control`, `struct sci_port_configuration_agent`, and the inline node-count/tag macros.

## `sources/bpf-next/drivers/scsi/isci/init.c`
- Purpose: module entry/probe layer. It declares PCI IDs, module parameters, sysfs attributes, libsas/scsi host templates, PCI init and IRQ setup, OEM/user parameter loading/validation flow, host allocation, probe/remove, and suspend/resume hooks.
- Important symbols/configuration: `isci_id_table` enumerates supported Intel device IDs; module params like `phy_gen`, `max_concurr_spinup`, timeout knobs, and `cable_selection_override` feed `sci_user_parameters_set()` and cable/AFE behavior; `isci_sht` and `isci_transport_ops` bind the driver into SCSI host and libsas frameworks.
- Dependencies: uses PCI managed-resource helpers, firmware/EFI option ROM probing helpers, libsas registration, and controller entrypoints from `host.c`. `isci_host_alloc()` bridges firmware/default parameters into live controller objects before `scsi_add_host()` and `sas_register_ha()`.
- Integration role: owns top-level lifecycle from module load to host scan. It decides firmware-source precedence: EFI variable/oprom first, then external firmware, then built-in defaults.
- Risks:
  - Probe path mixes several configuration sources and validation layers; fallback behavior is permissive and may mask platform misconfiguration.
  - `isci_setup_interrupts()` prefers MSI-X and falls back to shared INTx; partial MSI-X setup unwind must stay correct.
  - `isci_host_alloc()` returns `NULL` for many validation/init failures, collapsing specific failure causes into generic allocation-like behavior for callers.
- Study notes: follow `isci_pci_probe()` to understand real startup. `isci_host_alloc()` is the key constructor, and its ordering matters: defaults -> module params -> OEM params -> per-port/per-phy init -> `isci_host_init()` -> SCSI/libsas registration.

## `sources/bpf-next/drivers/scsi/isci/isci.h`
- Purpose: subsystem-wide base definitions for the `isci` driver: constants, queue sizing, global status enums, timer/state-machine infrastructure, endian conversion helper, and interrupt prototypes.
- Important symbols/configuration: hardware sizing constants (`SCI_MAX_*`, `SCU_MAX_*`) define controller limits and ring sizes; `check_sizes()` uses build-time assertions to enforce power-of-two assumptions; `enum sci_status`, `enum sci_io_status`, and `enum sci_task_status` are the common result vocabulary across the driver.
- Dependencies: relies on kernel timer, interrupt, and type APIs; included by most `isci` sources as the common low-level header.
- Integration role: provides the abstract control framework used by controller and PHY code. `struct sci_timer`, `sci_init_timer()`, `sci_mod_timer()`, `sci_del_timer()`, plus `struct sci_base_state_machine` underpin nearly every asynchronous flow.
- Risks: limits and tag sizing are ABI-like for the subsystem, so changes ripple through ring management, DMA allocation, and hardware register programming; the `sci_swab32_cpy()` helper assumes word-aligned buffers and “big endian dword” device framing semantics.
- Study notes: this is the right file to consult before reading implementation code. Understand the sizing macros, timer cancellation model, and `SCI_FAILURE_*` taxonomy first.

## `sources/bpf-next/drivers/scsi/isci/phy.c`
- Purpose: PHY-level implementation for `isci`: hardware register initialization, PHY start/stop/reset state machines, SAS/SATA link training, unsolicited frame handling, power-consumption gating, protocol detection, SAS address setup, and libsas PHY control callbacks.
- Important symbols/configuration: `sci_phy_link_layer_initialization()` programs link-layer identity, SAS addresses, link rates, SSC, timeout registers, and parity-correct PHY capabilities; `sci_phy_event_handler()` is the core event-driven substate machine for SAS vs SATA bring-up; `sci_phy_frame_handler()` consumes IAF and signature FIS unsolicited frames; `isci_phy_control()` exports reset/disable/get-events operations to libsas.
- Dependencies: depends on `host.h` for controller callbacks and power control, `phy.h` for state definitions, event-code/register macros, option ROM data for SAS addresses and SSC policy, and unsolicited frame services from host/UF code.
- Integration role: this file converts low-level SCU link events into higher-level controller/port/device state transitions. Controller startup in `host.c` eventually fans into `sci_phy_start()`, and ready/reset/link-down behavior feeds back into ports and libsas.
- Risks:
  - The start path is highly event-order dependent; many states explicitly handle “wrong protocol first” cases by switching training paths.
  - Hardware-specific A0/B0/C0/C1 behavior and SSC programming are revision-sensitive.
  - Timeouts (`SCIC_SDS_SIGNATURE_FIS_TIMEOUT`, `SCIC_SDS_SATA_LINK_TRAINING_TIMEOUT`) are central to recovery; badly tuned values can cause false restarts or slow discovery.
  - Broadcast-change handling can defer notifications until a PHY is assigned to a non-dummy port, so port association bugs can hide topology events.
- Study notes: read the state tables and `sci_phy_event_handler()` together. The main mental model is: stop engine -> start OOB -> detect SAS/SATA -> await speed/frame/power gates -> enter `SCI_PHY_READY` -> route events/reset from there.

## `sources/bpf-next/drivers/scsi/isci/phy.h`
- Purpose: PHY header defining `struct isci_phy`, PHY-specific protocol/property structs, timeout constants, the PHY state enum/table macro, and prototypes for PHY lifecycle/event/query functions.
- Important symbols/configuration: `SCIC_SDS_SIGNATURE_FIS_TIMEOUT` and `SCIC_SDS_SATA_LINK_TRAINING_TIMEOUT` configure SATA bring-up timing; `struct isci_phy` embeds the base state machine, owning port, protocol/linkrate, SATA timer, TL/LL register pointers, libsas `asd_sas_phy`, and received frame buffer; `enum sci_phy_states` formalizes the multi-stage SAS/SATA training path.
- Dependencies: includes libsas/SAS headers plus `isci.h` and local `sas.h`; most definitions are implemented in `phy.c` and used by controller/port/device code.
- Integration role: establishes the type and state contract for all PHY operations in the subsystem. `host.c` stores PHYs in `struct isci_host::phys`, `init.c` seeds libsas-visible fields through `isci_phy_init()`, and event handling relies on these definitions.
- Risks: `struct sci_phy_cap` and `struct sci_phy_proto` use packed bitfields, which are compiler/layout sensitive and tightly coupled to hardware register interpretation; the `PHY_STATES` macro trick is concise but makes the enum/string table relationship easy to break if edited carelessly.
- Study notes: start here before reading `phy.c`. The most useful anchors are `struct isci_phy`, `enum sci_phy_states`, and the comment blocks describing what each substate means.
