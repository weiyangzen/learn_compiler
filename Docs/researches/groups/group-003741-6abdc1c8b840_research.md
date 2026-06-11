## `sources/bpf-next/include/linux/amba/pl08x.h`
- Purpose: platform-facing contract for the ARM PrimeCell PL08x DMA driver; board code describes slave DMA channels, memcpy tuning, and mux/signal allocation hooks.
- Important symbols: `struct pl08x_channel_data` names DMA endpoints and fixed/muxed signal ranges; `struct pl08x_platform_data` supplies channel table, memcpy burst/bus width, LLI/memory bus masks, and `get_xfer_signal` / `put_xfer_signal` callbacks. `PL08X_AHB1/2`, `enum pl08x_burst_size`, and `enum pl08x_bus_width` are configuration enums.
- Dependencies/integration: depends on DMAEngine types (`struct dma_chan`, `struct dma_slave_map`) and platform code providing physical addresses / signal muxing policy. `pl08x_filter_id()` is only live under `CONFIG_AMBA_PL08X`.
- Risks/study notes: wrong `min_signal`/`max_signal` or `periph_buses` values will misroute or serialize transfers unexpectedly; the header is declarative only, so actual semantics depend on the driver honoring these fields consistently.

## `sources/bpf-next/include/linux/amba/serial.h`
- Purpose: register map, bit definitions, and platform data for AMBA UART variants (`PL010`, `PL011`, ST extensions, ZTE layout).
- Important symbols: large register-offset macro set (`UART01x_*`, `UART011_*`, `ST_UART011_*`, `ZX_UART011_*`); bitfield definitions for status/control/FIFO/DMA; `struct amba_pl010_data` exposes modem-control callback; `struct amba_pl011_data` carries DMA filter params, polling knobs, and init/exit hooks.
- Dependencies/integration: uses `BIT`, `GENMASK`, `FIELD_PREP_CONST`; integrates with serial drivers, DMAEngine, and platform/SoC-specific UART glue.
- Risks/study notes: multiple vendor layouts share names but differ in offsets and bit positions, especially ZTE and ST-specific registers; code consuming this header must select the correct register family or silently touch wrong hardware state.

## `sources/bpf-next/include/linux/amba/sp810.h`
- Purpose: minimal register definitions plus soft-reset helper for the ARM SP810 system controller.
- Important symbols: register offsets (`SCCTRL`, `SCSYSSTAT`, etc.), `SCCTRL_TIMERENnSEL_SHIFT(n)` for timer-selection bits, and `sysctl_soft_reset()` which writes slow mode then triggers reset through `SCSYSSTAT`.
- Dependencies/integration: depends on MMIO helpers from `linux/io.h`; intended for low-level platform/system-controller code.
- Risks/study notes: `sysctl_soft_reset()` is destructive by design and assumes the documented reset side effect of writing `SCSYSSTAT`; there is no readback or guardrail.

## `sources/bpf-next/include/linux/amd-iommu.h`
- Purpose: public kernel interface to AMD IOMMU detection, guest-assist/IRQ-remap hooks, performance-counter accessors, and SEV/SNP-related helpers.
- Important symbols: `amd_iommu_detect()`, AVIC/GA APIs (`amd_iommu_register_ga_log_notifier`, `amd_iommu_update_ga`, guest-mode activate/deactivate), perf-counter helpers (`amd_iommu_pc_*`), `get_amd_iommu()`, `amd_iommu_snp_disable()`, `amd_iommu_sev_tio_supported()`.
- Dependencies/integration: heavily gated by `CONFIG_AMD_IOMMU`, `CONFIG_IRQ_REMAP`, and `CONFIG_KVM_AMD_SEV`; consumers can compile unconditionally because disabled configs get inline stubs.
- Risks/study notes: disabled-config stubs usually return `0`/`false`, which is convenient but can mask missing-feature paths if callers do not distinguish “unsupported” from “successful no-op”.

## `sources/bpf-next/include/linux/amd-pmf-io.h`
- Purpose: interface for querying AMD Platform Management Framework / MP2 firmware sensor data and NPU metrics.
- Important symbols: `enum sfh_message_type`, `enum sfh_hpd_info`, `struct amd_sfh_info`, `enum laptop_placement`, `struct amd_pmf_npu_metrics`, `amd_get_sfh_info()`, `amd_pmf_get_npu_data()`.
- Dependencies/integration: simple type-only header used by AMD PMF clients and possibly user-facing telemetry/control paths in-kernel.
- Risks/study notes: arrays like `npu_busy[8]` imply multi-engine/slot metrics but semantics are not documented here; callers must rely on implementation docs for units, freshness, and per-index meaning.

## `sources/bpf-next/include/linux/annotate.h`
- Purpose: objtool annotation macros for inline asm and assembly code, emitting metadata into discard sections for control-flow validation, CET/ENDBR exceptions, livepatch extraction, and related analysis.
- Important symbols: low-level `__ASM_ANNOTATE`; C-side `ASM_ANNOTATE[_LABEL|_DATA]`; user macros like `ANNOTATE_NOENDBR`, `ANNOTATE_RETPOLINE_SAFE`, `ANNOTATE_IGNORE_ALTERNATIVE`, `ANNOTATE_UNRET_BEGIN`, `ANNOTATE_NOCFI_SYM`, `ANNOTATE_DATA_SPECIAL`.
- Dependencies/integration: tied to `CONFIG_OBJTOOL` and `linux/objtool_types.h`; dual-mode support for C inline asm and pure assembly.
- Risks/study notes: these macros intentionally suppress or steer objtool diagnostics, so misuse can hide real control-flow or CFI problems. The disabled-config stubs compile away completely, so correctness cannot rely on runtime effect.

## `sources/bpf-next/include/linux/anon_inodes.h`
- Purpose: API for creating anonymous inodes/files/FDs used by kernel subsystems that expose file-descriptor interfaces without backing filesystem objects.
- Important symbols: `anon_inode_getfile()`, `_getfile_fmode()`, `_create_getfile()`, `anon_inode_getfd()`, `_create_getfd()`.
- Dependencies/integration: consumers provide `file_operations`, private data, flags, optional `context_inode`; commonly used by eventfd-like or virtual FD subsystems.
- Risks/study notes: lifetime and security semantics come from the provided `file_operations` and context inode; this header exposes creation primitives only, so misuse can create powerful internal handles without normal pathname mediation.

## `sources/bpf-next/include/linux/aperture.h`
- Purpose: helpers for removing conflicting framebuffer/VGA owners before a new graphics driver claims an aperture.
- Important symbols: `devm_aperture_acquire_for_platform_device()`, `aperture_remove_conflicting_devices()`, `__aperture_remove_legacy_vga_devices()`, `aperture_remove_conflicting_pci_devices()`, and convenience wrapper `aperture_remove_all_conflicting_devices()`.
- Dependencies/integration: used by DRM/fb drivers; fully stubbed out when `CONFIG_APERTURE_HELPERS` is disabled.
- Risks/study notes: the convenience “remove all” helper targets the whole address space and is intentionally broad; stubbed success returns can hide missing conflict-removal on unsupported builds.

## `sources/bpf-next/include/linux/apm-emulation.h`
- Purpose: architecture-neutral APM emulation contract for reporting power state and queueing APM suspend events.
- Important symbols: `struct apm_power_info` with AC/battery status enums and lifetime fields; global hook `apm_get_power_status`; `apm_queue_event()`.
- Dependencies/integration: depends on legacy `apm_bios.h`; machine-specific code fills this structure for generic APM emulation logic.
- Risks/study notes: many fields use “unknown” sentinel values and comments state unset fields default safely, so consumers must tolerate partial implementations. This is legacy power-management plumbing.

## `sources/bpf-next/include/linux/apm_bios.h`
- Purpose: kernel-side APM BIOS definitions layered on top of the UAPI header, including GDT selectors, BIOS flags, persistent `apm_info`, and function codes.
- Important symbols: segment selectors `APM_CS`/`APM_DS`; `struct apm_info`; `APM_FUNC_*` command constants; `APM_DEVICE_BALL` chooses new vs old “all devices” ID based on negotiated version.
- Dependencies/integration: architecture-specific x86/APM code uses the global `apm_info` and these command values to talk to firmware.
- Risks/study notes: heavily legacy and architecture-coupled; `APM_DEVICE_BALL` is macro logic over mutable global state, so its value depends on initialization ordering.

## `sources/bpf-next/include/linux/apple-gmux.h`
- Purpose: detection and basic type classification for Apple `gmux` hardware on dual-GPU Macs.
- Important symbols: ACPI HID `GMUX_ACPI_HID`, port offsets, `enum apple_gmux_type`, probe helpers `apple_gmux_is_indexed()`, `apple_gmux_is_mmio()`, `apple_gmux_detect()`, and cheap presence test `apple_gmux_present()`.
- Dependencies/integration: requires ACPI, PNP, port I/O, and MMIO helpers; guarded by `CONFIG_APPLE_GMUX`.
- Risks/study notes: detection intentionally probes hardware and can distinguish false-positive ACPI enumeration from real presence; the fallback stub signature for `apple_gmux_detect()` uses `bool *indexed_ret`, which differs from the enabled form’s `enum apple_gmux_type *`, so consumers must compile only through the header interface, not hand-declare.

## `sources/bpf-next/include/linux/arch_topology.h`
- Purpose: common API for CPU topology, capacity/frequency invariance, and hardware-pressure tracking.
- Important symbols: per-CPU refs/scales (`capacity_freq_ref`, `arch_freq_scale`, `hw_pressure`), setters/getters, `enum scale_freq_source`, `struct scale_freq_data`, `struct cpu_topology`, and topology access macros under `CONFIG_GENERIC_ARCH_TOPOLOGY`.
- Dependencies/integration: ties scheduler/topology code to arch firmware parsing (`device_node`, ACPI helpers elsewhere), cpumasks, and per-CPU storage.
- Risks/study notes: much behavior is config- and architecture-dependent; callers on non-generic builds get very little. Study the difference between static topology IDs and dynamic frequency/hw-pressure scaling, since both affect scheduler capacity but come from separate mechanisms.

## `sources/bpf-next/include/linux/args.h`
- Purpose: tiny preprocessor metaprogramming helpers for counting variadic macro arguments and safe token concatenation.
- Important symbols: `COUNT_ARGS(...)` counts up to 15 payload args; `CONCATENATE(a, b)` expands then concatenates.
- Dependencies/integration: used by macro-heavy headers such as `arm-smccc.h`.
- Risks/study notes: count saturates at the 16th position and is not a general-purpose unbounded variadic counter; GNU `, ##X` semantics are assumed.

## `sources/bpf-next/include/linux/arm-cci.h`
- Purpose: public interface for ARM CCI coherent interconnect probing and port control.
- Important symbols: `cci_probed()`, port helpers `cci_ace_get_port()`, `cci_disable_port_by_cpu()`, `__cci_control_port_by_device/index()`, plus convenience enable/disable macros and `cci_enable_port_for_self()`.
- Dependencies/integration: depends on `asm/arm-cci.h`, DT `device_node`, and config gates `CONFIG_ARM_CCI` / `CONFIG_ARM_CCI400_PORT_CTRL`.
- Risks/study notes: unsupported builds return `-ENODEV` or `false`, so call sites must distinguish missing infrastructure from real runtime failures.

## `sources/bpf-next/include/linux/arm-smccc.h`
- Purpose: central definition of the ARM Secure Monitor Call Calling Convention, including function-ID composition, standard/vendor call IDs, versioning, quirk handling, and inline invocation helpers for SMC/HVC.
- Important symbols: `ARM_SMCCC_CALL_VAL`, owner/type/version constants, many predefined IDs (arch workarounds, KVM vendor calls, TRNG, PV time), `struct arm_smccc_res`, `struct arm_smccc_1_2_regs`, `struct arm_smccc_quirk`, low-level `__arm_smccc_smc/hvc`, and macro frontends `arm_smccc_*`, `arm_smccc_1_1_invoke`, `arm_smccc_1_2_invoke`.
- Dependencies/integration: depends on `linux/args.h` for variadic macro dispatch, UUID helpers, linkage types, and architecture opcode headers; used by firmware, PSCI, hypervisor, KVM, and security code.
- Risks/study notes: this header mixes ABI constants with tricky inline asm/register binding. Study the config split carefully: some calls are real functions, others collapse to zeroed results or `NOT_SUPPORTED`. The variadic interface assumes strict argument counts and register ordering.

## `sources/bpf-next/include/linux/arm_ffa.h`
- Purpose: FF-A transport ABI and kernel bus/device model for firmware partitions, direct/indirect messaging, memory sharing/lending, notifications, and partition discovery.
- Important symbols: FF-A function IDs (`FFA_*`, `FFA_FN64_*`, `FFA_FN_NATIVE`), error/version encodings, `struct ffa_device`, `struct ffa_driver`, `struct ffa_partition_info`, memory-descriptor structs (`ffa_mem_region*`), operation tables (`ffa_info_ops`, `ffa_msg_ops`, `ffa_mem_ops`, `ffa_cpu_ops`, `ffa_notifier_ops`, `ffa_ops`), and helpers like `ffa_emad_size_get()` / `ffa_mem_desc_offset()`.
- Dependencies/integration: builds on SMCCC IDs, device model, UUIDs, scatterlists, and `CONFIG_ARM_FFA_TRANSPORT`; acts as the contract between the transport core and FF-A client drivers.
- Risks/study notes: this is ABI-sensitive. Structure layout, version-conditioned fields (`impdef_val`, `ep_mem_offset`), and 32-bit vs 64-bit call selection matter. Miscomputing offsets or flags will break shared-memory handoff across VM/secure-world boundaries.

## `sources/bpf-next/include/linux/arm_mpam.h`
- Purpose: Arm MPAM / resctrl integration header for ACPI table parsing, MSC/RIS creation, requestor registration, and architecture-specific resctrl hooks.
- Important symbols: `enum mpam_msc_iface`, `enum mpam_class_types`, `MPAM_CLASS_ID_DEFAULT`, ACPI helpers `acpi_mpam_parse_resources()` / `acpi_mpam_count_msc()`, `mpam_ris_create()`, many `resctrl_arch_*` hooks, and `mpam_register_requestor()`.
- Dependencies/integration: depends on ACPI MPAM table types, `resctrl_types.h`, and `CONFIG_ACPI_MPAM` / `CONFIG_ARM64_MPAM_DRIVER`.
- Risks/study notes: much of the header is capability plumbing rather than implementation. Registration timing matters: `mpam_register_requestor()` can fail if user-visible limits were already published.

## `sources/bpf-next/include/linux/arm_sdei.h`
- Purpose: API for ARM Software Delegated Exception Interface event registration, enable/disable, GHES hookup, and arch-side dispatch.
- Important symbols: callback type `sdei_event_callback`, registration functions, local CPU mask/unmask helpers, `struct sdei_registered_event`, `sdei_event_handler()`, `sdei_api_event_context()`, and `sdei_arch_get_entry_point` override macro.
- Dependencies/integration: depends on UAPI SDEI definitions, GHES, optional `asm/sdei.h`, and `CONFIG_ARM_SDE_INTERFACE`; arch code and firmware event glue use the same event object.
- Risks/study notes: callbacks run in NMI context according to comments, so consumers must be extremely constrained. `sdei_event_unregister()` may return `EINPROGRESS` and must be retried.

## `sources/bpf-next/include/linux/armada-37xx-rwtm-mailbox.h`
- Purpose: mailbox message layout for Armada 37xx rWTM BIU communication.
- Important symbols: `struct armada_37xx_rwtm_tx_msg` with `command` and `args[16]`; `struct armada_37xx_rwtm_rx_msg` with `retval` and `status[16]`.
- Dependencies/integration: type-only contract shared between mailbox driver and its users.
- Risks/study notes: layout is the ABI; no packing attributes are present, so both sides assume normal kernel C layout for these fixed-width fields.

## `sources/bpf-next/include/linux/array_size.h`
- Purpose: common array-size utilities.
- Important symbols: `ARRAY_SIZE(arr)` with `__must_be_array` check; `ARRAY_END(arr)` yields one-past-last pointer.
- Dependencies/integration: relies on compiler helper from `linux/compiler.h`; ubiquitous across the tree.
- Risks/study notes: `ARRAY_SIZE` intentionally rejects pointers, which is the main safety property.

## `sources/bpf-next/include/linux/ascii85.h`
- Purpose: tiny inline ASCII85 encoder helpers.
- Important symbols: `ASCII85_BUFSZ`, `ascii85_encode_len()` returning `DIV_ROUND_UP(len, 4)`, `ascii85_encode()` converting one `u32` chunk to either `"z"` or 5 printable chars plus NUL.
- Dependencies/integration: depends on `linux/math.h` and basic types; likely used in debugging or compact textual encodings.
- Risks/study notes: `ascii85_encode_len()` counts encoded 32-bit groups, not final character bytes; callers must still budget for 1-char `"z"` compression vs 5-char expansion and terminators.

## `sources/bpf-next/include/linux/asn1.h`
- Purpose: canonical BER/DER/CER ASN.1 class/method/tag enumerations and bit constants.
- Important symbols: `enum asn1_class`, `enum asn1_method`, `enum asn1_tag`, `ASN1_CLASS_BITS`, `ASN1_CONS_BIT`, `ASN1_INDEFINITE_LENGTH`.
- Dependencies/integration: base header for the decoder/encoder bytecode machinery and any ASN.1 parser code.
- Risks/study notes: it defines only symbolic values; higher-level validation of length forms, long tags, and DER restrictions lives elsewhere.

## `sources/bpf-next/include/linux/asn1_ber_bytecode.h`
- Purpose: internal bytecode definitions for the kernel ASN.1 BER/DER/CER parser state machine.
- Important symbols: `asn1_action_t`, `struct asn1_decoder`, `enum asn1_opcode` with match/action/jump/end/return opcodes, helper macros `_tag`, `_tagn`, `_jump_target`, `_action`.
- Dependencies/integration: depends on `asn1.h`; generated decoders provide `machine` bytecode and `actions` tables consumed by `asn1_ber_decoder()`.
- Risks/study notes: opcode encoding is compact and non-obvious; semantics such as “odd-numbered slots are OR_SKIP” matter for reading generated tables. ABI is internal to the decoder generator/runtime, not a public external format.

## `sources/bpf-next/include/linux/asn1_decoder.h`
- Purpose: external entry point for executing ASN.1 BER decoder bytecode.
- Important symbols: forward declaration `struct asn1_decoder` and `asn1_ber_decoder()`.
- Dependencies/integration: paired with bytecode/action tables from `asn1_ber_bytecode.h`.
- Risks/study notes: this header is intentionally minimal; all interesting behavior lives in the generated machine and action callbacks.

## `sources/bpf-next/include/linux/asn1_encoder.h`
- Purpose: declarations for emitting ASN.1 primitive/sequence encodings.
- Important symbols: `asn1_oid_len()`, and encoder functions for integer, OID, tag, octet string, sequence, and boolean.
- Dependencies/integration: builds on ASN.1 constants and the bytecode header for shared types; used by code generating certs/keys/descriptors.
- Risks/study notes: all APIs are pointer-range based (`data`, `end_data`), so correct bounds management is delegated to callers/implementations.

## `sources/bpf-next/include/linux/assoc_array.h`
- Purpose: public API for the generic associative array container used in the kernel.
- Important symbols: `struct assoc_array`, callback table `struct assoc_array_ops`, edit handle `struct assoc_array_edit`, and operations like `assoc_array_find`, `insert`, `delete`, `clear`, `apply_edit`, `gc`, `iterate`, `destroy`.
- Dependencies/integration: available only with `CONFIG_ASSOCIATIVE_ARRAY`; keys are accessed chunkwise with `ASSOC_ARRAY_KEY_CHUNK_SIZE == BITS_PER_LONG`.
- Risks/study notes: mutation is two-phase via `assoc_array_edit`, which hints at RCU-friendly update patterns. Callers must supply correct key/object comparison semantics or tree invariants break logically, not structurally.

## `sources/bpf-next/include/linux/assoc_array_priv.h`
- Purpose: internal implementation details for the associative array tree structure and tagged-pointer encoding.
- Important symbols: fan-out constants, `struct assoc_array_node`, `struct assoc_array_shortcut`, `struct assoc_array_edit`, pointer-tag constants, and helpers like `assoc_array_ptr_is_meta/leaf/node/shortcut`, `assoc_array_*_to_ptr()`.
- Dependencies/integration: private companion to `assoc_array.h`; uses RCU and bit-tagged pointers.
- Risks/study notes: bottom-bit pointer tagging assumes alignment guarantees; shortcuts compress common prefixes. This is critical for understanding implementation complexity and debugging corruption, but not for normal consumers.

## `sources/bpf-next/include/linux/async.h`
- Purpose: asynchronous work scheduling API aimed at boot-time and device-init parallelism.
- Important symbols: `async_cookie_t`, `async_func_t`, `struct async_domain`, domain declaration macros `ASYNC_DOMAIN` / `_EXCLUSIVE`, scheduling helpers (`async_schedule*`), synchronization APIs (`async_synchronize_*`), `current_is_async()`, `async_init()`.
- Dependencies/integration: depends on lists, NUMA, and devices; supports global or per-domain tracking.
- Risks/study notes: exclusive domains do not participate in global `async_synchronize_full()`, which is easy to miss. Device variants use NUMA locality via `dev_to_node()`.

## `sources/bpf-next/include/linux/async_tx.h`
- Purpose: async transaction offload interface on top of DMAEngine for XOR, memcpy, RAID6 syndrome, recovery, and callback chaining.
- Important symbols: `struct dma_chan_ref`, `enum async_tx_flags`, `struct async_submit_ctl`, channel-selection helpers, `async_tx_issue_pending[_all]`, `init_async_submit()`, and the family of `async_*` operation prototypes.
- Dependencies/integration: tightly coupled to DMAEngine, optional `CONFIG_DMA_ENGINE`, `CONFIG_HAS_DMA`, and possible arch-specific `async_tx_find_channel`.
- Risks/study notes: synchronous fallback behavior is built into the API shape, so callers must understand flags like `ASYNC_TX_XOR_DROP_DST` and dependency/callback semantics. Stubbed or inlined-away behavior changes performance characteristics drastically while preserving call sites.

## `sources/bpf-next/include/linux/ata.h`
- Purpose: major libata protocol header: ATA/ATAPI constants, register bits, command opcodes, log pages, cable types, IDENTIFY word indices, PRD layout, and many inline capability decoders.
- Important symbols: enormous enum of ATA constants, `struct ata_bmdma_prd`, helper macros `ata_id_*`, inline feature tests (`ata_id_has_lba48`, `ata_id_has_trim`, etc.), geometry/sector-size helpers, and protocol/status utilities (`ata_ok`, `lba_28_ok`, `lba_48_ok`).
- Dependencies/integration: core contract for libata drivers, transport, error handling, SATAPI, PMP, power management, NCQ, zoned media, trusted computing, and DSM/TRIM support.
- Risks/study notes: this header encodes protocol knowledge from many ATA revisions. Many helpers validate “word N valid” bits before trusting fields; that pattern is essential. Mistakes here propagate widely because most ATA drivers consume these macros directly.

## `sources/bpf-next/include/linux/ata_platform.h`
- Purpose: platform-driver glue declarations for PATA/SATA devices not using standard PCI discovery.
- Important symbols: `struct pata_platform_info` with `ioport_shift`, `__pata_platform_probe()` helper, and `struct mv_sata_platform_data`.
- Dependencies/integration: used by platform ATA drivers and board files; probe helper expects resources, PIO mask, host template, and 16-bit mode flag.
- Risks/study notes: `ioport_shift` is the notable hardware-quirk knob; wrong spacing breaks register access across the whole host.

## `sources/bpf-next/include/linux/atalk.h`
- Purpose: in-kernel AppleTalk protocol definitions for routing, interfaces, sockets, DDP/AARP headers, timers, globals, and support hooks.
- Important symbols: `struct atalk_route`, `struct atalk_iface`, `struct atalk_sock`, `struct ddpehdr`, `struct elapaarp`, accessors `at_sk()`, `ddp_hdr()`, `aarp_hdr()`, global tables/locks, sysctl/proc init hooks.
- Dependencies/integration: depends on networking core, UAPI AppleTalk types, devices, sk_buffs, and optional proc/sysctl support.
- Risks/study notes: many globals are externally visible, reflecting older network-stack design. Packed AARP layout is ABI-sensitive. Feature presence often depends on compile-time config with stub init/exit helpers.

## `sources/bpf-next/include/linux/atm.h`
- Purpose: thin wrapper over ATM UAPI plus compat ioctl helper structure.
- Important symbols: `struct compat_atmif_sioc` under `CONFIG_COMPAT`.
- Dependencies/integration: included by ATM code needing both UAPI definitions and compat translation support.
- Risks/study notes: effectively a bridge header; almost all behavior lives elsewhere.

## `sources/bpf-next/include/linux/atm_tcp.h`
- Purpose: driver-specific operations contract for the ATM-over-TCP driver.
- Important symbols: `struct atm_tcp_ops` with attach/create/remove callbacks and `owner`; exported global `atm_tcp_ops`.
- Dependencies/integration: connects ATM core/VCC handling to the ATMTCP transport module.
- Risks/study notes: module ownership matters because callbacks cross subsystem boundaries.

## `sources/bpf-next/include/linux/atmdev.h`
- Purpose: core in-kernel ATM device/VCC API, object layouts, driver ops, accounting helpers, registration, notifiers, and ioctl extension hooks.
- Important symbols: `struct atm_vcc`, `struct atm_dev`, `struct atmdev_ops`, `struct atmphy_ops`, `struct atm_skb_data`, status/flag enums, accounting helpers (`atm_account_tx`, `atm_return_tx`, `atm_charge`, `atm_alloc_charge`), device ref helpers, registration APIs, and notifier/ioctl registration.
- Dependencies/integration: central header for ATM stack, sockets, sk_buffs, procfs, compat, sysfs/class devices, and module ownership.
- Risks/study notes: reference/accounting rules are subtle. `struct sock` is the first member of `atm_vcc`, and skb control buffer overlay via `ATM_SKB()` is ABI-like internal coupling. Driver callbacks span open/send/QoS/PHY/proc/ioctl paths, so lifetime discipline is critical.

## `sources/bpf-next/include/linux/atmel-isc-media.h`
- Purpose: V4L2 control-ID definitions for Atmel/Microchip Image Sensor Controller white-balance gains and offsets.
- Important symbols: `enum atmel_isc_ctrl_id` enumerating 8 custom controls anchored at `V4L2_CID_USER_ATMEL_ISC_BASE`.
- Dependencies/integration: intended for userspace-visible V4L2 control clusters implementing manual/auto white balance behavior described in comments.
- Risks/study notes: comments carry most of the design: controls are not generic sliders but part of an auto-cluster policy where auto mode leaves values readable/volatile and manual mode exposes direct tuning.

## `sources/bpf-next/include/linux/atmel-ssc.h`
- Purpose: hardware register map, device structure, and helper macros for Atmel SSC serial controller blocks.
- Important symbols: `struct atmel_ssc_platform_data`, `struct ssc_device`, resource management APIs `ssc_request()` / `ssc_free()`, exhaustive register offsets/field sizes/offsets, bitfield helpers `SSC_BIT/BF/BFEXT/BFINS`, and raw access macros `ssc_readl/writel`.
- Dependencies/integration: depends on platform devices, MMIO, DMA address types, clocks, and list management; used by SSC consumers such as audio drivers.
- Risks/study notes: this header is register-definition heavy. The field-size/offset macro pattern supports generic bit composition but is easy to misuse if values exceed field width. `__raw_readl/writel` imply no implicit barriers.

## `sources/bpf-next/include/linux/atmel_pdc.h`
- Purpose: shared register definitions for Atmel Peripheral Data Controller DMA-like engines.
- Important symbols: register offsets for receive/transmit pointer/count/current-next slots, control/status registers, enable/disable bits, and `ATMEL_PDC_SCND_BUF_OFF`.
- Dependencies/integration: low-level Atmel peripheral drivers use this to program PDC transfers.
- Risks/study notes: purely MMIO constants; semantics depend on peripheral-specific integration. The second-buffer offset constant is useful when code wants generic current/next register stepping.

## `sources/bpf-next/include/linux/atomic.h`
- Purpose: machine-independent front-end for atomic operations, especially memory-ordering wrappers layered atop arch-provided relaxed primitives.
- Important symbols: conditional-load helpers (`atomic_cond_read_*`, `atomic64_cond_read_*`), fence customization hooks (`__atomic_*_fence`), wrapper generators `__atomic_op_acquire/release/fence`, and inclusion of fallback/instrumented/atomic-long layers.
- Dependencies/integration: depends on `asm/atomic.h`, `asm/barrier.h`, and architecture support; this header is the bridge between arch atomics and generic callers.
- Risks/study notes: the core design assumption is “relaxed primitive exists, ordering is added here unless arch overrides.” Understanding which operations are arch-fully-ordered vs wrapper-ordered is essential when auditing memory ordering.
