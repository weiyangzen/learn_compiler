## `sources/bpf-next/drivers/misc/mei/hbm.c`
Purpose: implements the MEI Host Bus Message protocol state machine, request builders, and inbound dispatch for link bring-up, client enumeration, connect/disconnect, notifications, power gating, and DMA-related control paths.

Important symbols/configuration:
- `mei_hbm_start_req()`, `mei_hbm_start_wait()`, `mei_hbm_dispatch()` are the handshake core.
- `mei_hbm_config_features()` derives feature flags from negotiated HBM version into `dev->hbm_f_*`.
- `mei_hbm_prop_req()`, `mei_hbm_enum_clients_req()`, `mei_hbm_me_cl_add()` populate firmware client inventory.
- `mei_hbm_cl_res()` matches control responses to queued control callbacks in `dev->ctrl_rd_list`.
- Power/DMA helpers: `mei_hbm_pg()`, `mei_hbm_pg_enter_res()`, `mei_hbm_pg_exit_res()`, `mei_hbm_cl_dma_map_req()`, `mei_hbm_cl_dma_map_res()`.

Dependencies:
- Depends heavily on `struct mei_device` state and wait queues from `mei_dev.h`.
- Uses client helpers from `client.h` and HBM structure/constant definitions from `hbm.h`/`hw.h`.
- Sends transport messages via `mei_write_message()` and consumes payloads via `mei_read_slots()` indirectly through interrupt handling.

Integration role:
- Sits above hardware transports (`hw-me.c`, `hw-txe.c`) and below char-device/client logic.
- Drives transition from raw link reset to `MEI_HBM_STARTED`, enabling host-client objects and bus rescans.

Risks:
- State checking is strict; mismatched `dev_state`/`hbm_state` paths return `-EPROTO` and can force resets.
- Response matching for client DMA map/unmap scans `ctrl_rd_list` heuristically by pending op and mapping state, not by explicit response identifier.
- `mei_hbm_cl_res()` can return without waking a waiter if no matching callback is found.

Study notes:
- Read the `HOST_START_RES_CMD` branch first; it shows the full bring-up decision tree: capabilities -> DMA ring -> enumeration -> properties.
- The feature-gating logic is version-based, then capability response may further clear bits.

## `sources/bpf-next/drivers/misc/mei/hbm.h`
Purpose: public HBM interface for the MEI core plus the HBM protocol state enum.

Important symbols/configuration:
- `enum mei_hbm_state` defines handshake phases from `MEI_HBM_IDLE` through `MEI_HBM_STARTED`/`STOPPED`.
- Exposes request helpers such as `mei_hbm_start_req()`, `mei_hbm_cl_connect_req()`, `mei_hbm_pg()` and dispatch entry `mei_hbm_dispatch()`.

Dependencies:
- Forward-declares `mei_device`, `mei_msg_hdr`, `mei_cl`.
- Relies on HBM message/status/version definitions living in `hw.h`.

Integration role:
- Small contract layer between core/init/interrupt code and HBM implementation.

Risks:
- Header only declares a subset of HBM internals; many critical flows remain private to `hbm.c`.

Study notes:
- Use this file as the map of externally callable HBM services; the actual protocol details are in `hbm.c` and `hw.h`.

## `sources/bpf-next/drivers/misc/mei/hdcp/Kconfig`
Purpose: Kconfig entry for the optional MEI HDCP 2.2 client driver.

Important symbols/configuration:
- `config INTEL_MEI_HDCP` is `tristate`.
- Depends on `INTEL_MEI_ME`.
- Also requires at least one of `DRM_I915`, `DRM_XE`, or `COMPILE_TEST`.

Dependencies:
- Ties this driver to Intel display stacks and the MEI ME transport.

Integration role:
- Build-time gate for exposing HDCP-over-MEI support.

Risks:
- Dependency expression allows build coverage with `COMPILE_TEST`, so runtime availability still depends on matching firmware/device stack.

Study notes:
- The help text explicitly frames this as a service bridge for Intel display drivers, not a standalone HDCP implementation.

## `sources/bpf-next/drivers/misc/mei/hdcp/Makefile`
Purpose: build rule for the HDCP client module.

Important symbols/configuration:
- `obj-$(CONFIG_INTEL_MEI_HDCP) += mei_hdcp.o`.

Dependencies:
- Controlled entirely by the Kconfig symbol above.

Integration role:
- Single-object module wiring.

Risks:
- None in logic; this is straightforward build plumbing.

Study notes:
- Confirms the HDCP implementation is self-contained in `mei_hdcp.c`.

## `sources/bpf-next/drivers/misc/mei/hdcp/mei_hdcp.c`
Purpose: MEI client driver translating Intel display HDCP 2.2 operations into synchronous ME firmware command exchanges, then binding those ops into the i915 component framework.

Important symbols/configuration:
- Command wrappers like `mei_hdcp_initiate_session()`, `mei_hdcp_verify_receiver_cert_prepare_km()`, `mei_hdcp_get_session_key()`, `mei_hdcp_enable_authentication()`, `mei_hdcp_close_session()`.
- `mei_hdcp_ops` exports the translation layer as `struct i915_hdcp_ops`.
- Component glue: `mei_component_master_bind()`, `mei_hdcp_component_match()`, `mei_hdcp_probe()`.
- MEI client identity is fixed by `MEI_UUID_HDCP` and `mei_hdcp_tbl`.

Dependencies:
- Uses MEI client-bus APIs: `mei_cldev_enable/send/recv/disable`.
- Consumes DRM/i915 HDCP interfaces and component framework.
- Request/response structs and constants come from included HDCP headers, not shown here.

Integration role:
- Bridges display driver HDCP state machine to ME firmware services.
- Registers as a `mei_cl_driver`, then exposes itself as a component master so i915 can bind to it.

Risks:
- All firmware exchanges are synchronous `send` then `recv`; long or stalled firmware paths directly block caller context.
- Most failures collapse to `-EIO` after checking `header.status`, so caller loses detailed firmware reason codes.
- `verify_mprime` allocates a variable-size command using `data->k`; correctness depends on caller-populated topology sizes.

Study notes:
- The repeated request pattern is consistent: fill header/port, `mei_cldev_send()`, `mei_cldev_recv()`, validate `header.status`, copy HDCP payload back.
- Component matching is topology-based: it matches Intel VGA-class PCI display devices sharing the same PCH ancestry as the MEI device.

## `sources/bpf-next/drivers/misc/mei/hdcp/mei_hdcp.h`
Purpose: minimal local header for the HDCP MEI client.

Important symbols/configuration:
- Only includes `<drm/display/drm_hdcp.h>`.

Dependencies:
- Entire API surface is inherited from DRM headers.

Integration role:
- Placeholder include point for the C file.

Risks:
- No local abstractions; all structure coupling is external.

Study notes:
- This file exists mainly for local include consistency.

## `sources/bpf-next/drivers/misc/mei/hw-me-regs.h`
Purpose: register and PCI ID definition header for classic ME/PCH/GSC-style MEI hardware.

Important symbols/configuration:
- Large list of Intel PCI device IDs from early ICH through newer platforms.
- PCI config offsets `PCI_CFG_HFS_1`..`PCI_CFG_HFS_6` and bit masks for D0i3, firmware SKU, PXP boot type, etc.
- MMIO register offsets: `H_CSR`, `ME_CSR_HA`, `H_D0I3C`, `H_HPG_CSR`, buffer window registers.
- Bit definitions for host/ME ready/reset/interrupt and D0i3/PGI control.

Dependencies:
- Used by `hw-me.c` for MMIO and PCI-config access logic.

Integration role:
- Hardware ABI contract for the ME transport implementation.

Risks:
- Bitfield misuse here would break reset, interrupt, or low-power sequencing across platforms.
- Device ID list is static and platform-specific; missing IDs would prevent binding.

Study notes:
- The important split is PCI config FW status vs MMIO transport control.
- `H_CSR`/`ME_CSR_HA` define the core ring-buffer transport state.

## `sources/bpf-next/drivers/misc/mei/hw-me.c`
Purpose: ME-family hardware transport backend implementing register IO, reset/startup, interrupt handling, power-gating/D0i3 flows, polling fallback, and platform configuration tables.

Important symbols/configuration:
- Low-level MMIO helpers: `mei_me_reg_read/write()`, `mei_hcsr_read/write()`, `mei_me_mecsr_read()`.
- Transport hooks: `mei_me_hbuf_write()`, `mei_me_read_slots()`, `mei_me_count_full_read_slots()`.
- Reset/start path: `mei_me_hw_config()`, `mei_me_hw_reset()`, `mei_me_hw_ready_wait()`, `mei_me_hw_start()`.
- Low-power flows: `mei_me_pg_enter_sync()`, `mei_me_pg_exit_sync()`, D0i3 helpers and legacy PG helpers.
- IRQ handling: `mei_me_irq_quick_handler()`, `mei_me_irq_thread_handler()`, `mei_me_polling_thread()`.
- Platform config matrix: `struct mei_cfg`, `mei_cfg_list[]`, `mei_me_get_cfg()`, `mei_me_dev_init()`.

Dependencies:
- Uses generic core callbacks from `interrupt.c`, `init.c`, and HBM via `mei_hbm_pg()`.
- Consumes hardware constants from `hw-me-regs.h` and shared version/transport definitions from `hw.h`.
- Tracepoints emitted via `mei-trace.h`.

Integration role:
- Supplies the `mei_hw_ops` vtable for mainstream ME/PCH/GSC devices.
- Converts device-specific transport semantics into the generic MEI core interface.

Risks:
- Reset and power-gating flows interleave wait queues, runtime PM, and interrupt-state transitions; race handling is critical.
- `mei_me_irq_thread_handler()` schedules resets aggressively on malformed read/write outcomes.
- D0i3 logic force-restores `H_RDY` on wake, implying firmware/hardware can drop readiness bits unexpectedly.

Study notes:
- The `mei_me_hw_ops` table is the best summary of what the generic core expects from a transport.
- The config section at the bottom is important: generation quirks, DMA sizing, TRC support, and firmware exclusion logic are data-driven.

## `sources/bpf-next/drivers/misc/mei/hw-me.h`
Purpose: declarations for the ME transport backend and per-platform configuration model.

Important symbols/configuration:
- `struct mei_cfg` packages FW status layout, quirk probe, kind string, DMA sizes, and capability bits.
- `struct mei_me_hw` stores MMIO base, IRQ, PG state, D0i3 support, FW status reader, and polling-thread state.
- `enum mei_cfg_idx` enumerates configuration table indices that must match `mei_cfg_list[]`.

Dependencies:
- Pulls in `mei_dev.h`, `client.h`, and kernel PCI/IRQ headers.
- Works with `hw-me.c` as the implementation.

Integration role:
- Defines the hardware-private tail structure hung off `struct mei_device->hw`.

Risks:
- The enum/table synchronization note is real: mismatches would select the wrong transport configuration.

Study notes:
- `to_me_hw(dev)` explains the common pattern used throughout the backend: `struct mei_device` is allocated with trailing hardware-private storage.

## `sources/bpf-next/drivers/misc/mei/hw-txe-regs.h`
Purpose: register and timeout definitions for TXE/SeC-style MEI hardware using separate SEC and bridge BARs.

Important symbols/configuration:
- Timeouts such as `SEC_ALIVENESS_WAIT_TIMEOUT`, `SEC_READY_WAIT_TIMEOUT`.
- BAR indices `SEC_BAR`, `BRIDGE_BAR`.
- IPC register offsets for input/output doorbells, payload RAM, interrupt status/mask, readiness/aliveness HICR/SICR registers.
- Flattening constants for high-level interrupt hierarchy and payload size (`PAYLOAD_SIZE` = 64 bytes).

Dependencies:
- Used by `hw-txe.c` and `hw-txe.h`.

Integration role:
- Describes the alternate transport ABI distinct from classic `H_CSR`/ring-buffer ME hardware.

Risks:
- This interface depends on coordination across two BAR spaces and explicit readiness/aliveness handshakes; wrong register ordering would desynchronize host and firmware.

Study notes:
- TXE uses fixed payload RAM plus doorbells, not the circular buffer model used by `hw-me.c`.

## `sources/bpf-next/drivers/misc/mei/hw-txe.c`
Purpose: TXE/SeC transport backend implementing aliveness/readiness handshakes, fixed-size payload writes/reads, interrupt translation, reset/start logic, and TXE-specific `mei_hw_ops`.

Important symbols/configuration:
- Register accessors for SEC and bridge BARs: `mei_txe_sec_reg_*`, `mei_txe_br_reg_*`.
- Power/aliveness handling: `mei_txe_aliveness_set_sync()`, `mei_txe_aliveness_wait()`, `mei_txe_pg_state()`.
- Readiness helpers: `mei_txe_readiness_get()`, `mei_txe_readiness_wait()`.
- Transport I/O: `mei_txe_write()`, `mei_txe_read_hdr()`, `mei_txe_read()`.
- Interrupt path: `mei_txe_check_and_ack_intrs()`, `mei_txe_irq_quick_handler()`, `mei_txe_irq_thread_handler()`.
- Device init: `mei_txe_dev_init()`.

Dependencies:
- Uses generic core handlers `mei_irq_read_handler()`, `mei_irq_write_handler()`, HBM PG enums, and shared structures from `mei_dev.h`/`client.h`.
- Hardware constants come from `hw-txe-regs.h`.

Integration role:
- Alternate backend for TXE devices where transport semantics are message-RAM/doorbell based rather than ring-buffer based.

Risks:
- `mei_txe_write()` requires both aliveness asserted and input-ready state; otherwise writes fail with `-EAGAIN`.
- Interrupt state is manually flattened into `hw->intr_cause`; correctness depends on explicit ack ordering.
- Reset/startup assumes aliveness/readiness settle within short fixed timeouts.

Study notes:
- The key conceptual model is host/firmware readiness plus aliveness, then single-message payload exchange via doorbells.
- `TXE_HBUF_DEPTH` is synthetic and only mimics queue depth for the generic core.

## `sources/bpf-next/drivers/misc/mei/hw-txe.h`
Purpose: declarations and private state for the TXE transport backend.

Important symbols/configuration:
- Flattened interrupt bits `TXE_INTR_*`.
- `struct mei_txe_hw` stores BAR pointers, aliveness/readiness state, synthetic slot count, aliveness wait queue, and flattened interrupt causes.
- Exposes `mei_txe_dev_init()`, IRQ handlers, and `mei_txe_aliveness_set_sync()`.

Dependencies:
- Includes `hw.h` and `hw-txe-regs.h`.

Integration role:
- Hardware-private state definition paired with `hw-txe.c`.

Risks:
- `intr_cause` combines different hardware interrupt domains into a shared bitmask; bit assignment stability matters.

Study notes:
- `to_txe_hw(dev)` mirrors the ME backend pattern of appending hardware-private storage after `struct mei_device`.

## `sources/bpf-next/drivers/misc/mei/hw.h`
Purpose: shared hardware/protocol ABI header covering timeouts, negotiated HBM versions/features, command IDs, statuses, and on-wire HBM/ext-header structures.

Important symbols/configuration:
- Timeout constants for ready/connect/HBM/PG/D0i3/MKHI flows.
- Driver-advertised HBM version `2.2` and feature-threshold version macros for PGI, DR, VT, GSC, capability, client DMA.
- HBM command IDs like `HOST_START_REQ_CMD`, `MEI_HBM_CAPABILITIES_REQ_CMD`, `MEI_HBM_CLIENT_DMA_MAP_REQ_CMD`.
- On-wire structs: `mei_msg_hdr`, `mei_bus_message`, `hbm_*` requests/responses, client properties, capability, notification, DMA setup/map, and extended header formats for VTAG and GSC.

Dependencies:
- Consumed across almost every file in this subset.

Integration role:
- Central protocol contract between MEI core, transport backends, and firmware.

Risks:
- Packed structure layouts are ABI-critical.
- `struct mei_msg_hdr` bitfields and extended-header size arithmetic are central to parsing correctness.
- Version-threshold macros directly affect feature enablement in `hbm.c`.

Study notes:
- This is the most important schema file for understanding the rest of the subsystem.
- Pay attention to the distinction between HBM control messages (`host_addr=me_addr=0`) and client messages.

## `sources/bpf-next/drivers/misc/mei/init.c`
Purpose: MEI core lifecycle management: state-string helpers, firmware status formatting, reset/start/restart/stop flows, and base device initialization.

Important symbols/configuration:
- `mei_reset()`, `mei_start()`, `mei_restart()`, `mei_stop()` are the main lifecycle entry points.
- `mei_device_init()` initializes locks, queues, work items, wait queues, default timeouts, client maps, and runtime flags.
- `mei_cancel_work()` stops reset/bus/timer workers.
- `mei_fw_status2str()` formats FW status arrays.

Dependencies:
- Invokes hardware backend ops through wrappers like `mei_hw_reset()`/`mei_hw_start()`.
- Uses HBM helpers for protocol reset/start.
- Tied to work and wait logic from `interrupt.c` and broader `mei_dev.h`.

Integration role:
- Connects transport reset/start to higher-level protocol bring-up and overall device state machine.

Risks:
- `mei_reset()` intentionally continues software cleanup even if hardware reset fails; callers must handle partially reset state.
- Consecutive reset limit disables the device after repeated failures.
- Many paths drop and reacquire the device lock indirectly through lower-level waits.

Study notes:
- `mei_device_init()` is the place to learn default timeout policy and initial queue topology.
- `mei_start()` loops `mei_reset()` until it returns success, then waits for HBM start completion.

## `sources/bpf-next/drivers/misc/mei/interrupt.c`
Purpose: generic interrupt-bottom-half logic for parsing inbound MEI messages, dispatching HBM/client payloads, advancing queued writes, and handling stall/connect timers.

Important symbols/configuration:
- Read path: `mei_irq_read_handler()`, `mei_cl_irq_read_msg()`, `mei_irq_discard_msg()`.
- Write path: `mei_irq_write_handler()`, `mei_cl_irq_read()`, `mei_cl_irq_disconnect_rsp()`.
- Completion path: `mei_irq_compl_handler()`.
- Timer path: `mei_schedule_stall_timer()`, `mei_timer()`, `mei_connect_timeout()`.

Dependencies:
- Works atop transport-provided primitives like `mei_read_hdr()`, `mei_read_slots()`, `mei_hbuf_empty_slots()`.
- Uses HBM dispatch from `hbm.c` and client queue helpers from `client.h`.

Integration role:
- Shared logic used by both `hw-me.c` and `hw-txe.c` thread handlers after transport-specific IRQ acknowledgement.

Risks:
- Header parsing is delicate: extended headers and DMA-ring length adjustments depend on correct slot arithmetic.
- Unknown extended header types set callback status to protocol error and still complete/discard.
- `mei_timer()` can call `mei_reset()` directly under device lock on stalled init or connect timeout.

Study notes:
- `hdr_is_hbm()`/`hdr_is_fixed()` explain message routing rules.
- `mei_irq_write_handler()` shows the prioritization order: complete waiting writes, then control writes, then normal writes.

## `sources/bpf-next/drivers/misc/mei/main.c`
Purpose: character-device frontend and sysfs surface for MEI, including open/read/write/ioctl/poll/fsync/fasync, device registration, and class/module initialization.

Important symbols/configuration:
- File ops: `mei_open()`, `mei_release()`, `mei_read()`, `mei_write()`, `mei_ioctl()`, `mei_poll()`, `mei_fsync()`, `mei_fasync()`.
- Connection flows: `mei_ioctl_connect_client()`, `mei_ioctl_connect_vtag()`, `mei_vt_support_check()`.
- Notification ioctls: `IOCTL_MEI_NOTIFY_SET/GET` handled via helper functions.
- Sysfs attrs: `fw_status`, `hbm_ver`, `hbm_ver_drv`, `tx_queue_limit`, `fw_ver`, `dev_state`, `trc`, `kind`.
- Registration: `mei_register()`, `mei_deregister()`, `mei_init()`, `mei_exit()`.

Dependencies:
- Depends on client/core helpers for connection, read/write queueing, notification, and state changes.
- Uses `struct mei_device` produced by hardware drivers and exposes it as `/dev/mei*`.

Integration role:
- User/kernel boundary for MEI clients and operational observability.

Risks:
- Several operations sleep after dropping the device lock and revalidate connection state on resume; callers must tolerate `-ENODEV` after waits.
- VTAG reconnect logic can replace the current `mei_cl` with an existing one shared across file pointers.
- `tx_queue_limit` is runtime-tunable via sysfs and directly affects backpressure behavior.

Study notes:
- `mei_ioctl_connect_vtag()` is the most specialized path here; it implements shared MEI connections partitioned by virtual tags.
- `mei_set_devstate()` also triggers sysfs notification for `dev_state`.

## `sources/bpf-next/drivers/misc/mei/mei-trace.c`
Purpose: defines and exports MEI tracepoints.

Important symbols/configuration:
- `CREATE_TRACE_POINTS` with `mei-trace.h`.
- Exports `mei_reg_read`, `mei_reg_write`, and `mei_pci_cfg_read`.

Dependencies:
- Consumed by transport code that emits tracepoints around register access.

Integration role:
- Runtime instrumentation hook for low-level debugging without changing transport logic.

Risks:
- None substantial; the `__CHECKER__` guard is there for sparse compatibility.

Study notes:
- Pair this with `mei-trace.h` to see actual event payloads and formatting.

## `sources/bpf-next/drivers/misc/mei/mei-trace.h`
Purpose: tracepoint definitions for MMIO and PCI config access.

Important symbols/configuration:
- `TRACE_EVENT(mei_reg_read)`, `TRACE_EVENT(mei_reg_write)`, `TRACE_EVENT(mei_pci_cfg_read)`.
- Each event records device name, register label, offset, value, and for PCI config reads the return code.

Dependencies:
- Used by `hw-me.c` and `hw-txe.c` register access wrappers.

Integration role:
- Standardized tracing surface for transport-level observability.

Risks:
- Low risk; output fidelity depends on callers passing meaningful register-name strings.

Study notes:
- The transport backends call these tracepoints in hot paths, so they are useful for reconstructing reset/IRQ/PG sequences during debugging.
