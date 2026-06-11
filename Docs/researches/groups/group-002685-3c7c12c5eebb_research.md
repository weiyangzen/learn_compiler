## `sources/bpf-next/drivers/net/ipa/ipa_endpoint.c`
- Core endpoint lifecycle and data-path implementation for IPA: validates endpoint descriptors, programs per-endpoint hardware registers, manages RX buffer replenishment, parses RX/status payloads, drives suspend/resume/reset, and exposes setup/enable/teardown entry points used by `ipa_main`, `ipa_modem`, `ipa_interrupt`, and GSI callbacks.
- Important symbols: `ipa_status_extract()` decodes 8-word IPA status records with IPA-version-specific field layouts; `ipa_endpoint_init_*()` family writes `ENDP_*` registers for checksum/QMAP/aggregation/HOLB/DMA/seq/status/resource-group behavior; `ipa_endpoint_skb_tx()`, `ipa_endpoint_replenish()`, `ipa_endpoint_trans_complete()`, and `ipa_endpoint_trans_release()` bridge sk_buffs/pages to GSI transactions.
- Risks/study notes: logic is heavily version-gated (`IPA_VERSION_4_0/4_2/4_5/5_0` boundaries matter); `ipa_qtime_val()`’s v5.0 “10 ms granularity” branch divides by `100`, which does not match the comment; `hol_block_timer_encode()` computes `select` but encodes constant `1`; `ipa_endpoint_status_tag_valid()` treats any nonzero `STATUS_MASK` as “valid tag” instead of checking `IPA_STATUS_MASK_TAG_VALID`; `ipa_endpoint_status_parse()` lacks an explicit `len <= resid` check before subtracting, so malformed status data would be worth auditing.

## `sources/bpf-next/drivers/net/ipa/ipa_endpoint.h`
- Declares endpoint naming, configuration, and runtime state shared across the IPA driver; this header is the contract between endpoint management and higher layers like modem/netdev, power management, and setup code.
- Important symbols: `enum ipa_endpoint_name` defines the AP/modem logical endpoints; `struct ipa_endpoint_tx`, `struct ipa_endpoint_rx`, and `struct ipa_endpoint_config` encode per-endpoint hardware policy; `struct ipa_endpoint` carries resolved runtime state including `channel_id`, `endpoint_id`, `netdev`, and RX replenish state.
- Study notes: `IPA_AGGR_GRANULARITY`, `IPA_MTU`, `IPA_ENDPOINT_MAX`, and replenish flags are compile-time assumptions used in `ipa_main.c` build checks and in endpoint programming; many behaviors depend on union members being interpreted strictly by `toward_ipa`.

## `sources/bpf-next/drivers/net/ipa/ipa_gsi.c`
- Thin adapter layer from generic GSI callbacks into IPA endpoint handling and network queue accounting.
- Important symbols: `ipa_gsi_trans_complete()` and `ipa_gsi_trans_release()` map `trans->channel_id` through `ipa->channel_map` into `ipa_endpoint_*`; `ipa_gsi_channel_tx_queued()`/`_completed()` update Linux netdev BQL-style queue accounting when an endpoint is attached to a netdev.
- Risks/study notes: correctness depends on `ipa->channel_map[channel_id]` being initialized for all AP-owned channels before callbacks fire; `ipa_gsi_endpoint_data_empty()` defines “empty” only as `GSI_EE_AP && !tlv_count`, so non-AP entries are never considered empty.

## `sources/bpf-next/drivers/net/ipa/ipa_gsi.h`
- Public declarations for the IPA-facing GSI callback shim.
- Important symbols: completion/release hooks plus queue accounting hooks are intended for registration with GSI; `ipa_gsi_endpoint_data_empty()` is reused by endpoint validation/init logic.
- Study notes: header guard name `_IPA_GSI_TRANS_H_` is slightly misleading versus filename, but functional.

## `sources/bpf-next/drivers/net/ipa/ipa_interrupt.c`
- Implements the separate IPA IRQ domain: allocates the threaded IRQ, manages per-interrupt enable masks, handles microcontroller and suspend interrupts, and wires runtime-PM-safe interrupt servicing.
- Important symbols: `struct ipa_interrupt` stores global mask and per-endpoint `suspend_enabled` bitmap; `ipa_isr_thread()` powers the device, filters `IPA_IRQ_STTS` by enabled bits, dispatches via `ipa_interrupt_process()`, and clears spurious disabled interrupts; `ipa_interrupt_suspend_enable()/disable()` program `IRQ_SUSPEND_EN` and lazily enable/disable the global `IPA_IRQ_TX_SUSPEND`.
- Risks/study notes: `ipa_interrupt_suspend_control()` uses `__change_bit()` instead of explicit set/clear, so duplicate enable/disable calls could desynchronize software state from hardware; handling is version-sensitive because IPA 3.0 lacks suspend control/clear behavior.

## `sources/bpf-next/drivers/net/ipa/ipa_interrupt.h`
- Interface for IPA interrupt setup/control used by endpoint, power-management, and main driver code.
- Important symbols: per-endpoint suspend interrupt control, simulated suspend interrupt for aggregation workaround, global IPA interrupt type enable/disable, and init/config/deconfig entry points.
- Study notes: comments clarify the perspective mismatch in `TX_SUSPEND` naming: it arrives on AP RX endpoints even though hardware names it from IPA’s perspective.

## `sources/bpf-next/drivers/net/ipa/ipa_main.c`
- Top-level platform driver: probes matched IPA hardware, assembles subsystem init/config/setup phases, selects firmware-loading strategy, and coordinates teardown/remove paths.
- Important symbols: `ipa_setup()` performs post-GSI setup requiring immediate commands; `ipa_config()` performs powered register/memory/interrupt/endpoint/resource/modem configuration; `ipa_probe()` stages `ipa_reg_init()`, `ipa_mem_init()`, `gsi_init()`, `ipa_endpoint_init()`, `ipa_smp2p_init()`, runtime PM bring-up, optional firmware load, and `ipa_setup()`.
- Risks/study notes: version-specific hardware init is centralized here (`ipa_hardware_config_*()`); `ipa_hardware_config_qsb()` appears to overwrite QMB0 read settings when `qsb_count > 1` because the second-master block uses `val = ...` instead of `|=`; the remove path intentionally aborts cleanup if modem stop fails, preferring leak over possible crash.

## `sources/bpf-next/drivers/net/ipa/ipa_mem.c`
- Manages IPA-local shared memory, zeroing/setup commands, DMA scratch memory, IMEM/SMEM IOMMU mappings, and validation of configured memory regions.
- Important symbols: `ipa_mem_find()` looks up configured regions; `ipa_mem_setup()` issues immediate commands to initialize header/proc/modem regions and programs `LOCAL_PKT_PROC_CNTXT`; `ipa_mem_config()` discovers hardware shared-memory bounds from `SHARED_MEM_SIZE`, allocates coherent zeroing memory, writes canaries, and verifies special alignment requirements.
- Risks/study notes: `ipa_mem_valid()` logs missing required regions but does not return failure after that loop, so incomplete region tables may slip through; SMEM/IMEM are mapped with direct IOVA=phys assumptions; region validity is tightly version-gated by `ipa_mem_id_valid()` and `ipa_mem_id_required()`.

## `sources/bpf-next/drivers/net/ipa/ipa_mem.h`
- Defines the IPA shared-memory model used by memory setup, table configuration, and QMI handshake code.
- Important symbols: `enum ipa_mem_id` enumerates all known local-memory regions, including optional/versioned stats/filter/route/NAT areas and the pseudo `IPA_MEM_END_MARKER`; `struct ipa_mem` carries `offset`, `size`, and `canary_count`; `IPA_MEM_MAX` caps temporary DMA zero buffers.
- Study notes: comments encode important invariants: offsets are post-canary, mostly 8-byte aligned, modem memory size is only 4-byte aligned, and UC event ring must be 1024-byte aligned.

## `sources/bpf-next/drivers/net/ipa/ipa_modem.c`
- Exposes the modem-facing IPA datapath as a Linux `net_device`, handles TX/RX data-path glue, and integrates modem SSR events with IPA recovery.
- Important symbols: `ipa_open()`/`ipa_stop()` enable and disable AP modem TX/RX endpoints under runtime PM; `ipa_start_xmit()` enforces QMAP protocol, coordinates netdev queue stop/wake around runtime PM, and hands skbs to `ipa_endpoint_skb_tx()`; `ipa_modem_start()`/`ipa_modem_stop()` create and destroy the `rmnet_ipa%d` device and bind endpoint `netdev` pointers.
- Risks/study notes: queue/power interaction is intentionally conservative to avoid ordering races; `ipa_modem_crashed()` is the recovery sequence after SSR or clean stop, pausing modem endpoints, clearing HOLB, resetting tables/exception routing, stopping the netdev, and zeroing modem-owned memory.

## `sources/bpf-next/drivers/net/ipa/ipa_modem.h`
- Public modem/netdev interface for the rest of the IPA driver.
- Important symbols: modem lifecycle (`ipa_modem_start/stop`), RX injection helper (`ipa_modem_skb_rx`), suspend/resume hooks called from power management, and SSR notifier registration helpers (`ipa_modem_config/deconfig`).
- Study notes: intentionally narrow API; most policy lives in `ipa_modem.c`.

## `sources/bpf-next/drivers/net/ipa/ipa_power.c`
- Runtime/system PM implementation for IPA clocks and interconnect bandwidth, plus optional register-retention control through AOSS QMP.
- Important symbols: `struct ipa_power` stores core clock, QMP handle, and bulk ICC descriptors; `ipa_power_enable()/disable()` bracket core clock + interconnect state; `ipa_runtime_suspend()/resume()` suspend endpoints/GSI before power-off and restore them after power-on; `ipa_suspend()/resume()` wrap system-suspend around PM-runtime force suspend/resume while masking the IPA IRQ line.
- Risks/study notes: correctness depends on `ipa->setup_complete` gating endpoint/GSI suspend/resume; `ipa_power_retention()` is best-effort and logs QMP send failures only; build-time/runtime config comes from `ipa_power_data` supplied by SoC-specific `ipa_data`.

## `sources/bpf-next/drivers/net/ipa/ipa_power.h`
- Declares power-management entry points and exposes `ipa_pm_ops` to the platform driver.
- Important symbols: `ipa_core_clock_rate()` is consumed by endpoint HOL-block timer encoding for pre-v4.5 hardware; `ipa_power_retention()` is used for crash/power-collapse policy; `ipa_power_init()/exit()` create and destroy the power-management block.
- Study notes: header is intentionally minimal because most PM behavior is driven through `dev_pm_ops`.

## `sources/bpf-next/drivers/net/ipa/ipa_qmi.c`
- Implements the AP/modem QMI handshake that gates modem datapath startup and communicates shared-memory layout plus microcontroller readiness.
- Important symbols: dual handles in `ipa_qmi` are used asymmetrically, with server-side handlers for `INDICATION_REGISTER` and `DRIVER_INIT_COMPLETE`, and a client-side lookup/request flow for `INIT_DRIVER`; `ipa_qmi_ready()` is the central state machine that starts the modem netdev once `modem_ready` and `uc_ready` are both true and any required `INIT_COMPLETE` indication has been sent.
- Risks/study notes: `init_modem_driver_req()` uses a `static` request struct shared across calls/devices and mutates only some fields per boot; stats “size” fields are populated as `ipa->mem_offset + mem->size`, which looks inconsistent with the documented “size” semantics and deserves scrutiny.

## `sources/bpf-next/drivers/net/ipa/ipa_qmi.h`
- Declares the QMI handshake state container and setup/teardown hooks.
- Important symbols: `struct ipa_qmi` tracks both handles, the modem QRTR socket address, the deferred INIT_DRIVER work item, and readiness flags (`initial_boot`, `uc_ready`, `modem_ready`, `indication_requested`, `indication_sent`).
- Study notes: the comments explain the two-phase boot distinction clearly; `ipa_qmi_setup()` is called only after `ipa_setup()` because it depends on initialized hardware state.

## `sources/bpf-next/drivers/net/ipa/ipa_qmi_msg.c`
- Pure message-schema file: defines `qmi_elem_info` arrays for all IPA QMI request/response/indication payloads and nested structs.
- Important symbols: encoder tables for `ipa_indication_register_*`, `ipa_driver_init_complete_*`, `ipa_init_complete_ind`, nested memory descriptors (`ipa_mem_bounds`, `ipa_mem_array`, `ipa_mem_range`), and the large `ipa_init_modem_driver_req/rsp`.
- Study notes: this is ABI-relevant serialization metadata; TLV IDs and field ordering must stay aligned with the modem-side QMI contract.

## `sources/bpf-next/drivers/net/ipa/ipa_qmi_msg.h`
- Defines the wire-format structs, message IDs, and size constants for the AP/modem IPA QMI protocol.
- Important symbols: message IDs `0x20/0x21/0x22/0x35`; fixed max receive sizes; `struct ipa_init_modem_driver_req` encodes the memory layout, endpoints, and SSR/UC state the AP sends to the modem.
- Risks/study notes: comments distinguish fields whose “end” means byte end vs maximum array index; this header is intended to be private to QMI code, so changes here are protocol changes.

## `sources/bpf-next/drivers/net/ipa/ipa_reg.c`
- IPA register lookup and mapping layer: validates register IDs against hardware version, selects the correct register-definition table, and maps the MMIO window.
- Important symbols: `ipa_reg_id_valid()` centralizes per-version register presence checks; `ipa_reg()` wraps `reg(ipa->regs, reg_id)` with validation; `ipa_reg_init()` selects the `ipa_regs_v*` table and ioremaps the `"ipa-reg"` resource.
- Study notes: most other files rely on this layer plus generic `reg_*` helpers for field encoding/offset calculation, so version gating here is foundational.

## `sources/bpf-next/drivers/net/ipa/ipa_reg.h`
- Master register/field taxonomy for the IPA block, including register IDs, field IDs, and enum values used when programming hardware.
- Important symbols: `enum ipa_reg_id` spans common, endpoint, interrupt, timing, resource, and version-specific cache/hash registers; many companion enums define field identities and semantic enum values such as `ipa_cs_offload_en`, `ipa_nat_type`, `ipa_aggr_en`, `ipa_aggr_type`, `ipa_seq_type`, and `ipa_irq_id`.
- Study notes: comments are essential because the same register name often changes semantics or field presence across IPA versions; this header is the ABI surface between driver logic and register tables in the unseen `ipa_regs_v*` definitions.

## `sources/bpf-next/drivers/net/ipa/ipa_resource.c`
- Programs IPA source/destination resource-group limits from SoC configuration data.
- Important symbols: `ipa_resource_limits_valid()` checks supported group counts and rejects nonzero limits for unsupported groups; `ipa_resource_config_src()` and `_dst()` split limit programming across `{01,23,45,67}` register banks; `ipa_resource_config_common()` encodes min/max pairs into MMIO.
- Study notes: there is no deconfig path because resource partitioning is treated as one-way hardware initialization; build-time assumption caps resource groups at 8.

## `sources/bpf-next/drivers/net/ipa/ipa_resource.h`
- Small public interface for resource-group programming.
- Important symbols: `ipa_resource_config()` is the sole exported entry point, consuming opaque `ipa_resource_data`.
- Study notes: header comment says “Return: true/false” but function actually returns `int`, so the documentation is stale.

## `sources/bpf-next/drivers/net/ipa/ipa_smp2p.c`
- Handles modem/AP SMP2P coordination for two things: modem-triggered “GSI setup ready” notification and modem queries about whether IPA power is currently on.
- Important symbols: `struct ipa_smp2p` stores SMEM state handles/bits, IRQ numbers, notification state, and a panic notifier; `ipa_smp2p_notify()` publishes power validity/enabled bits and may take a PM-runtime reference; `ipa_smp2p_modem_setup_ready_isr()` runs `ipa_setup()` when the modem was chosen as firmware/GSI loader.
- Risks/study notes: power-query notification intentionally retains a PM-runtime reference until `ipa_smp2p_notify_reset()` or exit; setup IRQ disable uses a mutex to serialize with shutdown, but normal setup ISR itself does not take that mutex, so the interlock is only partial by design.

## `sources/bpf-next/drivers/net/ipa/ipa_smp2p.h`
- Public SMP2P lifecycle/control interface used by probe/remove and modem crash paths.
- Important symbols: init/exit, setup-IRQ disable, and notification-state reset.
- Study notes: semantics are narrow and modem-specific; all protocol details live in `ipa_smp2p.c`.

## `sources/bpf-next/drivers/net/ipa/ipa_sysfs.c`
- Exposes lightweight sysfs introspection for IPA version, offload flavor, and selected endpoint IDs.
- Important symbols: `ipa_version_string()`/`ipa_offload_string()` map internal version to user-visible strings; `ipa_endpoint_id_is_visible()` hides endpoint-ID attributes unless the endpoint is defined; four `attribute_group`s are exported for main driver registration.
- Study notes: offload reporting is simplified to `MAPv4` vs `MAPv5` based only on `IPA_VERSION_4_5`; endpoint attributes are backed by `ipa->name_map`, so they are only meaningful after endpoint init.

## `sources/bpf-next/drivers/net/ipa/ipa_sysfs.h`
- Declares the sysfs attribute groups consumed by `ipa_main.c`.
- Important symbols: `ipa_attribute_group`, `ipa_feature_attribute_group`, `ipa_endpoint_id_attribute_group`, and `ipa_modem_attribute_group`.
- Study notes: no logic here; it is purely the export surface for sysfs registration.
