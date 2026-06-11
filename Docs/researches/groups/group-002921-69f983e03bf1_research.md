## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_devlink.h`
- Purpose: declares devlink-facing flash/coredump data model for the IOSM modem path, including firmware image header layout, coredump region bookkeeping, and the devlink SIO channel state.
- Important symbols: `IOSM_DEVLINK_MAGIC_HEADER`, `struct iosm_devlink_image` (packed on-wire FLS header), `struct iosm_devlink` (ties devlink, PCIe, flash params, EBL context, coredump regions), `enum iosm_rpsi_cmd_code`, `enum iosm_flash_comp_type`.
- Dependencies/integration: depends on kernel `devlink` plus internal `iosm_ipc_imem`, `iosm_ipc_imem_ops`, and `iosm_ipc_pcie`; its structs are consumed directly by flash/bootstrap code and IMEM devlink open/read/write helpers.
- Risks/study notes: constants encode protocol ABI and file format assumptions; `IOSM_DEVLINK_HDR_SIZE` must stay consistent with packed struct layout, and coredump region counts/sizes are hard-coded, so this header is the anchor for any flashing or coredump compatibility review.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_flash.c`
- Purpose: implements ROM/PSI/EBL/FLS flashing transport over the devlink control channel, including EBL packet formatting, erase flows, SWID reads, and coredump-trigger detection during PSI boot.
- Important symbols: `ipc_flash_proc_format_ebl_pack`, `ipc_flash_send_receive`, `ipc_flash_boot_psi`, `ipc_flash_boot_ebl`, `ipc_flash_send_fls`, `ipc_flash_download_region`, `ipc_flash_full_erase`.
- Dependencies/integration: uses devlink I/O wrappers (`ipc_imem_sys_devlink_*`), MMIO execution-stage checks, devlink status notifications, and coredump entrypoints; it is the active protocol layer sitting above `iosm_ipc_imem_ops.c`.
- Risks: many raw casts (`u16 *`, `u32 *`, struct overlays on modem buffers) assume little-endian/alignment; `ipc_flash_proc_check_ebl_rsp()` logs entries when `error_code` is zero, which looks suspicious; large region writes trust firmware header fields and only partially validate size/state transitions.
- Study notes: follow the boot order `link_establish -> boot_psi -> boot_ebl -> set_capabilities/read_swid -> send_fls`; the split between ROM-path PSI transfer and pipe-based EBL/FLS transfer is the main behavioral boundary.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_flash.h`
- Purpose: defines flash/EBL protocol constants, message formats, and public flashing entrypoints used by the IOSM bootstrap implementation.
- Important symbols: package IDs in `enum iosm_flash_package_type`, OOS action/type enums, EBL capability offsets in `enum iosm_ebl_rsp`, `struct iosm_flash_msg_control`, `struct iosm_flash_data`, `struct iosm_swid_table`.
- Dependencies/integration: paired tightly with `iosm_ipc_flash.c` and `iosm_ipc_devlink.h`; sizes and offsets here define the modem wire protocol and EBL response buffer interpretation.
- Risks/study notes: buffer sizes, timeout values, and magic numeric offsets are protocol-critical and mostly undocumented in code; any modem generation mismatch would surface here first, so compare these constants against firmware/ABI docs before changing behavior.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem.c`
- Purpose: core shared-memory/pipe state machine for the modem link: phase tracking, IRQ dispatch, timer-driven doorbell updates, channel lifecycle, runtime bring-up, and cleanup.
- Important symbols: phase helpers (`ipc_imem_phase_update`, `ipc_imem_phase_get_string`), IRQ pipeline (`ipc_imem_handle_irq`), runtime worker (`ipc_imem_run_state_worker`), channel open/close/allocation helpers, multiple hrtimer callbacks, `ipc_imem_init`/`ipc_imem_cleanup`.
- Dependencies/integration: central coordinator for MMIO, PCIe, protocol, mux, devlink, WWAN ports, trace/debugfs, and task queue code; downlink dispatch routes control traffic to devlink/trace/wwan and WWAN traffic to MUX decode.
- Risks: heavy concurrency across IRQ/taskqueue/workqueue/hrtimers; channel state and completion ordering are subtle, especially around `OFF_REQ`, runtime transition, and pending UL/DL drains; `ipc_imem_sys_devlink_close()` later mutates `nr_of_channels`, so call paths touching channel counts deserve scrutiny.
- Study notes: the key control flow is `ipc_imem_init -> ipc_imem_config -> phase/IPC init -> IRQ-driven RUN transition -> run_state_worker`; for bugs, read this file together with `protocol`, `imem_ops`, and `mux_codec`.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem.h`
- Purpose: declares the IMEM object model, channel/pipe abstractions, phase enums, timers, and public APIs that the rest of the driver uses to manage shared memory transport.
- Important symbols: `struct ipc_pipe`, `struct ipc_mem_channel`, `enum ipc_phase`, `struct iosm_imem`, timer and timeout constants, `IPC_CB()` helper over `skb->cb`.
- Dependencies/integration: foundational header shared across PCIe, protocol, mux, port, flash, and devlink layers; it defines the object graph that almost every source file navigates.
- Risks/study notes: the state model is explicit here; understanding `IMEM_CHANNEL_*`, `IPC_P_*`, and the fixed `IPC_MEM_MAX_CHANNELS`/`IPC_MEM_MAX_PIPES` limits is required before reviewing any higher layer behavior.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem_ops.c`
- Purpose: exposes higher-level IMEM operations for WWAN sessions, control ports, devlink flashing, PSI ROM transfer, and blocking devlink reads/writes.
- Important symbols: `ipc_imem_sys_wwan_open/close/transmit`, `ipc_imem_sys_port_open/close`, `ipc_imem_sys_cdev_write`, `ipc_imem_sys_devlink_open/close/read/write`, `ipc_imem_sys_psi_transfer`.
- Dependencies/integration: bridges user-facing WWAN/control/devlink consumers to the lower IMEM channel machinery; ROM-phase PSI transfer bypasses normal pipe transport and uses MMIO scratchpad plus a completion handshake.
- Risks: `ipc_imem_sys_devlink_write()` tests `if (ret > 0)` after PSI transfer, so negative failures do not trigger the crash-signature path; `ipc_imem_sys_devlink_close()` decrements `nr_of_channels`, which is unusual given static channel definitions; read/write paths block on completions and are sensitive to missed IRQs.
- Study notes: this file is the best map of which APIs each upper layer should call in each modem phase; separate ROM-only PSI behavior from PIPE-based runtime/bootloader behavior when tracing issues.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem_ops.h`
- Purpose: publishes the system-facing IMEM ops API and a few transport timeouts/session bounds.
- Important symbols: `IPC_READ_TIMEOUT`, `PSI_START_DEFAULT_TIMEOUT`, `BOOT_CHECK_DEFAULT_TIMEOUT`, `IP_MUX_SESSION_START/END`, prototypes for port/wwan/devlink operations.
- Dependencies/integration: included by WWAN port code, mux codec, devlink/flash code, and other callers that need transport entrypoints rather than raw IMEM internals.
- Risks/study notes: mostly interface contract; review together with `imem_ops.c` to understand which operations are synchronous, blocking, or phase-restricted.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_irq.c`
- Purpose: implements doorbell register writes and MSI IRQ registration/dispatch for the PCIe endpoint.
- Important symbols: `ipc_doorbell_fire`, `ipc_msi_interrupt`, `ipc_acquire_irq`, `ipc_release_irq`.
- Dependencies/integration: couples PCIe BAR layout from `iosm_ipc_pcie` to the IMEM IRQ processing path; every CP->AP interrupt eventually lands in `ipc_imem_irq_process`.
- Risks/study notes: only one MSI vector is requested, so all IRQ semantics are multiplexed through the IMEM/taskqueue stack; doorbell register offsets are hardware-defined and must match `pcie.c` configuration.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_irq.h`
- Purpose: small interface header for doorbell firing and IRQ lifecycle.
- Important symbols: prototypes for `ipc_doorbell_fire`, `ipc_release_irq`, `ipc_acquire_irq`.
- Dependencies/integration: used by PCIe and PM layers to fire device/HPDA/sleep interrupts.
- Risks/study notes: no logic here; the important context is that doorbell IRQ numbers are defined in `iosm_ipc_protocol.h`.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mmio.c`
- Purpose: wraps the modem scratchpad/MMIO region: validates boot stage, reads chip info/version/capabilities, exposes execution/IPC state, and writes PSI/context/AP-window fields.
- Important symbols: MMIO offset constants, `ipc_mmio_init`, `ipc_mmio_get_exec_stage`, `ipc_mmio_get_ipc_state`, `ipc_mmio_config`, `ipc_mmio_set_psi_addr_and_size`, `ipc_mmio_update_cp_capability`.
- Dependencies/integration: consumed by IMEM init, flash bootstrap, protocol shared-memory setup, and capability-based MUX configuration; `ipc_mmio_update_cp_capability()` selects `MUX_AGGREGATION` vs `MUX_LITE`.
- Risks: boot-time validity depends on polling a magic execution stage and exact chip-info size `60`; offset definitions are hard-coded ABI, so hardware revisions would break early init here.
- Study notes: this file is the hardware contract summary; read it first when reasoning about boot phases, capability negotiation, or PSI handoff.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mmio.h`
- Purpose: declares MMIO-visible enums, capability bits, offset/container structs, and MMIO API prototypes.
- Important symbols: `enum ipc_mem_device_ipc_state`, `enum rom_exit_code`, `enum ipc_mem_exec_stage`, `struct iosm_mmio`, capability bits `DL_AGGR`, `UL_AGGR`, `UL_FLOW_CREDIT`.
- Dependencies/integration: shared across IMEM, flash, PCIe, and protocol layers; the execution-stage enum is the backbone of the driver phase machine.
- Risks/study notes: the magic stage values are externally visible ABI; note that capability booleans in `struct iosm_mmio` are latched software interpretations, not raw register values.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux.c`
- Purpose: manages the logical MUX object and session/channel lifecycle for WWAN IP multiplexing once the modem reaches runtime.
- Important symbols: `ipc_mux_init`, `ipc_mux_schedule`, `ipc_mux_channel_create`, `ipc_mux_session_open`, `ipc_mux_session_close`, `ipc_mux_deinit`, `ipc_mux_check_n_restart_tx`.
- Dependencies/integration: sits above IMEM channel open/close and below WWAN networking; relies on `mux_codec` for actual packet/command encode-decode and on WWAN callbacks for TX flow control.
- Risks: session/channel state machine is compact but fragile; errors during first-session open transition push the MUX to `MUX_S_ERROR`, and cleanup must handle partially initialized per-session ADB/QLT memory.
- Study notes: this file owns control-plane state, while `mux_codec.c` owns data-plane encoding; keep those responsibilities separate when debugging.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux.h`
- Purpose: defines the public MUX API, session/state enums, command payload structs, aggregation table formats, and the main `iosm_mux` state structure.
- Important symbols: command IDs, `enum mux_event`, `enum mux_state`, `enum ipc_mux_protocol`, `struct mux_session`, `struct mux_adb`, `struct mux_acb`, `struct iosm_mux`.
- Dependencies/integration: shared by MUX control and codec code; also depends on protocol, WWAN, and IMEM types.
- Risks/study notes: many structs are direct wire-format representations; session arrays are fixed at `IPC_MEM_MUX_IP_SESSION_ENTRIES == 8`, which constrains all higher-level WWAN session handling.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux_codec.c`
- Purpose: implements the MUX data/control codec: builds ACB/ADB/ADGH frames, decodes downlink command/data blocks, handles flow control/credits, and schedules UL encoding work.
- Important symbols: `ipc_mux_dl_decode`, `ipc_mux_dl_acb_send_cmds`, `ipc_mux_ul_trigger_encode`, `ipc_mux_ul_data_encode`, `ipc_mux_ul_adb_finish`, `ipc_mux_ul_encoded_process`, helpers for ADGH/ADB/QLTH/FCTH decode.
- Dependencies/integration: uses IMEM task queue, WWAN receive/flow-control hooks, PCIe skb allocation/free, and session state from `iosm_mux`; it is the performance-critical packet path.
- Risks: extensive pointer arithmetic over skb payloads and variable-length tables; several decode paths rely on minimal bounds checks plus `array_index_nospec`; UL flow accounting (`ul_flow_credits`, `ul_data_pend_bytes`) is stateful and easy to desynchronize under error paths.
- Study notes: separate lite mode (`ADGH`, `MUX_SIG_CMDH`, QLT/FCT) from aggregation mode (`ADBH/ADTH/ACBH`); the send path batches per-session queues round-robin and is worth tracing with flow-control thresholds in hand.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux_codec.h`
- Purpose: declares MUX codec constants, wire-format headers, thresholds, and codec entrypoints.
- Important symbols: signatures like `IOSM_AGGR_MUX_SIG_ADBH`, thresholds such as `IPC_MEM_MUX_UL_FLOWCTRL_LOW_B` / `_HIGH_B`, `struct mux_cmdh`, `struct mux_acbh`, `struct mux_adbh`, `struct mux_adgh`, `struct ipc_mem_lite_gen_tbl`.
- Dependencies/integration: consumed by both control and codec implementations; these definitions describe the exact over-the-wire framing for both lite and aggregation protocols.
- Risks/study notes: protocol signatures and threshold constants are central to interoperability and throughput behavior; changing them would alter on-wire semantics or backpressure behavior, not just local implementation details.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pcie.c`
- Purpose: top-level PCI driver: probe/remove, BAR mapping, IRQ setup, DMA capability enablement, PM hooks, skb DMA helpers, and hibernation notifier handling.
- Important symbols: `ipc_pcie_probe`, `ipc_pcie_remove`, `ipc_pcie_resources_request`, `ipc_pcie_config_init`, `ipc_pcie_suspend/resume`, `ipc_pcie_addr_map/unmap`, `ipc_pcie_alloc_skb`, module init/exit.
- Dependencies/integration: creates the root `iosm_pcie` object, then initializes IMEM; owns PCI BAR numbers, MSI vector count, BIOS ACPI sleep-policy readout, and all DMA mapping for skb transport.
- Risks: probe failure unwinding crosses PCI, MMIO, IRQ, and IMEM layers; PM behavior differs by BIOS-selected `D0L12` vs `D3L2`; unregister/re-register on hibernation is unusual and worth checking for races with existing users.
- Study notes: this is the outermost lifecycle file; when tracking a device bring-up bug, follow `probe -> resources_request -> ipc_imem_init`.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pcie.h`
- Purpose: declares the PCIe device object, DMA skb control block, sleep-state enum, and exported PCIe helper APIs.
- Important symbols: `struct iosm_pcie`, `struct ipc_skb_cb`, `enum ipc_ul_usr_op`, BAR/doorbell constants, `IPC_MSI_VECTORS`.
- Dependencies/integration: used nearly everywhere transport buffers move; `IPC_CB()` from `imem.h` overlays this control block onto skb private storage.
- Risks/study notes: the skb control block layout is part of internal ABI across IMEM/MUX/PCIe paths, so any extension must fit within `skb->cb`.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pm.c`
- Purpose: implements modem/host power-management coordination, including device sleep notifications, host sleep state transitions, HPDA doorbell gating, and active-wait handling.
- Important symbols: `ipc_pm_signal_hpda_doorbell`, `ipc_pm_trigger`, `ipc_pm_wait_for_device_active`, `ipc_pm_prepare_host_sleep`, `ipc_pm_prepare_host_active`, `ipc_pm_dev_slp_notification`, `ipc_pm_init`.
- Dependencies/integration: called by protocol and PCIe suspend/resume paths; fires doorbells through macros from `pm.h` and uses completions to synchronize active transitions.
- Risks: multiple interacting state machines (`host_pm_state`, `ap_state`, `cp_state`, `pm_cond`) make correctness highly order-dependent; pending HPDA updates are deferred under some sleep states, so missed wakeups or stuck completions can stall data flow.
- Study notes: treat `ipc_pm_trigger()` as the state transition core; read it together with protocol suspend/resume wrappers and PM-related IRQ handling.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pm.h`
- Purpose: defines PM doorbell macros, host/device PM enums, condition bitfield, PM object state, and PM APIs.
- Important symbols: `ipc_cp_irq_sleep_control`, `ipc_cp_irq_hpda_update`, `enum ipc_mem_host_pm_state`, `enum ipc_mem_dev_pm_state`, `union ipc_pm_cond`, `struct iosm_pm`.
- Dependencies/integration: shared by protocol and PCIe layers; doorbell IRQ numbers come from protocol header.
- Risks/study notes: this header documents the expected state machines well; use it as the legend when reading PM transitions in `pm.c`.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_port.c`
- Purpose: registers control-plane WWAN ports and maps WWAN port callbacks to IMEM control-channel open/close/write operations.
- Important symbols: `ipc_port_ctrl_start`, `ipc_port_ctrl_stop`, `ipc_port_ctrl_tx`, `ipc_port_init`, `ipc_port_deinit`, `ipc_wwan_ctrl_ops`.
- Dependencies/integration: sits between kernel WWAN core (`wwan_create_port`, `wwan_remove_port`) and IMEM ops; instantiated during runtime worker channel setup.
- Risks/study notes: thin wrapper, so most behavior comes from IMEM; failures here usually reflect channel allocation/open issues rather than port-layer logic.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_port.h`
- Purpose: declares the control-port wrapper struct and init/deinit API.
- Important symbols: `struct iosm_cdev` with `wwan_port`, `ipc_imem`, `pcie`, `channel`, and channel ID.
- Dependencies/integration: included by IMEM ops and port implementation; this is the object that WWAN core stores as per-port driver data.
- Risks/study notes: no logic, but it clarifies ownership: WWAN port object is separate from IMEM channel allocation/open state.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol.c`
- Purpose: owns IPC message-ring request/response flow, protocol shared-memory allocation, PM wrapper calls, and suspend/resume host-sleep messaging.
- Important symbols: `ipc_protocol_msg_send`, `ipc_protocol_tq_msg_send`, `ipc_protocol_doorbell_trigger`, `ipc_protocol_suspend`, `ipc_protocol_resume`, `ipc_protocol_init`, `ipc_protocol_deinit`.
- Dependencies/integration: depends on protocol-ops helpers for ring prep/process, IMEM task queue for async send/remove, PM layer for sleep transitions, and MMIO for context-info publication.
- Risks: synchronous message send waits on completions with timeout and then manually clears `rsp_ring` references; timeout and response-race handling is subtle, especially if late completions arrive after local abandonment.
- Study notes: this is the control-plane counterpart to the data-plane MUX/pipe logic; follow shared-memory layout setup here before reading lower-level message-ring ops.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol.h`
- Purpose: declares protocol-level constants, shared-memory structures, protocol object state, and exported control/PM APIs.
- Important symbols: doorbell IRQ IDs, `IPC_MEM_MSG_ENTRIES`, timeout constants, `struct ipc_protocol_context_info`, `struct ipc_protocol_device_info`, `struct ipc_protocol_ap_shm`, `struct iosm_protocol`.
- Dependencies/integration: shared by IMEM, PM, PCIe, and protocol ops; describes the AP-visible layout that the modem reads from coherent shared memory.
- Risks/study notes: the shared-memory struct layout is ABI-critical; any field/order/size change would affect modem firmware interoperability, so this header is a key review point for binary-tooling relevance.
