## `sources/bpf-next/drivers/thunderbolt/dma_port.c`
- Purpose: implements the Thunderbolt DMA-capable mailbox path used to access switch flash/NVM and issue maintenance commands even in safe mode.
- Important symbols/config:
  - `struct tb_dma_port` stores owning `tb_switch`, discovered DMA/NHI port, mailbox base, and a small scratch buffer.
  - Mailbox register layout is encoded by `MAIL_DATA`, `MAIL_IN`, `MAIL_OUT` and their bitfields; `DMA_PORT_TIMEOUT` and `DMA_PORT_RETRIES` control retry/poll behavior.
  - `dma_port_read()` / `dma_port_write()` wrap config channel transactions through `tb_cfg_request_*`.
  - `dma_find_port()` probes candidate ports `{3,5,7}` for `TB_TYPE_NHI`.
  - Public operations: `dma_port_flash_read()`, `dma_port_flash_write()`, `dma_port_flash_update_auth()`, `dma_port_flash_update_auth_status()`, `dma_port_power_cycle()`.
- Dependencies: `tb_cfg_request_sync`, `tb_route`, `tb_nvm_read_data`, `tb_nvm_write_data`, mailbox/status constants from `tb_regs.h`, switch/controller objects from `tb.h`.
- Integration role: this is the low-level flash transport used by NVM/DROM code for non-active flash writes, active region reads, auth/update sequencing, and switch power cycling.
- Risks:
  - Status mapping is intentionally narrow; unknown firmware status becomes `-EIO`.
  - Flash write path treats CSS header writes specially via `DMA_PORT_CSS_ADDRESS`; callers must respect size/address semantics.
  - Completion polling depends on mailbox bit clearing; firmware stalls surface as `-ETIMEDOUT`.
- Study notes: read this with `nvm.c` and `eeprom.c`; the design is “config-space mailbox as block device”, not direct memory-mapped flash access.

## `sources/bpf-next/drivers/thunderbolt/dma_port.h`
- Purpose: public interface for DMA mailbox-backed flash/control operations.
- Important symbols/config:
  - `DMA_PORT_CSS_ADDRESS` and `DMA_PORT_CSS_MAX_SIZE` define the special CSS header write area/limit.
  - Opaque `struct tb_dma_port` plus alloc/free/read/write/auth/power-cycle entry points.
- Dependencies: includes `tb.h`; concrete implementation lives in `dma_port.c`.
- Integration role: header consumed by switch/NVM/DROM code to access flash and power/auth operations without exposing mailbox internals.
- Risks: the API exposes raw flash offsets and buffer sizes; correctness depends on caller-level address discipline.
- Study notes: this file is the contract boundary; implementation details like port discovery and status decoding stay private.

## `sources/bpf-next/drivers/thunderbolt/dma_test.c`
- Purpose: debug/test driver exposing a Thunderbolt XDomain DMA traffic test via debugfs.
- Important symbols/config:
  - Ring sizing and packet parameters: `DMA_TEST_TX_RING_SIZE`, `DMA_TEST_RX_RING_SIZE`, `DMA_TEST_FRAME_SIZE`, `DMA_TEST_MAX_PACKETS`.
  - `struct dma_test` tracks XDomain service binding, TX/RX rings, hop IDs, packet counters, expected link characteristics, error/result state, completion, lock, debugfs directory.
  - `dma_test_start_rings()` allocates rings/hop IDs, optionally enables E2E flow control for loopback cases, enables XDomain paths, and starts rings.
  - `dma_test_submit_rx()` / `dma_test_submit_tx()` allocate per-frame buffers, DMA-map them, and queue `ring_frame`s.
  - `DMA_TEST_DEBUGFS_ATTR(...)` macro generates validated debugfs setters/getters for lanes/speed/packet counts.
  - `test_store()` is the main test execution path; `status_show()` reports outcome.
  - Module init builds the service property directory (`"dma_test"`) and registers a `tb_service_driver`.
- Dependencies: Thunderbolt service/XDomain APIs, ring APIs from NHI layer, DMA mapping APIs, debugfs, property directory helpers.
- Integration role: end-to-end exerciser for DMA rings and XDomain path setup; validates link speed/width/bonding and packet integrity from userspace-triggered debugfs writes.
- Risks:
  - `dma_test_pattern` is filled through `((u32 *)dma_test_pattern)[i] = data_value++` while `data_value` is `u64`; only low 32 bits are stored.
  - Cleanup relies on callbacks after ring stop; partial submission failures depend on ring teardown correctness.
  - Test serialization is per-service via `dt->lock`, but debugfs removal during activity only removes entries, not active in-flight test state.
- Study notes: useful for understanding how higher layers consume `tb_ring_*`, `tb_xdomain_enable_paths()`, and service discovery/property registration.

## `sources/bpf-next/drivers/thunderbolt/domain.c`
- Purpose: core Thunderbolt “domain” and service-bus management layer; bridges `tb_cm_ops` implementations to Linux device/bus infrastructure.
- Important symbols/config:
  - `tb_bus_type` defines the Thunderbolt bus with `match/probe/remove/shutdown`.
  - Service matching flows through `match_service_id()`, `__tb_service_match()`, `tb_service_match()`.
  - Domain sysfs attributes: `boot_acl`, `deauthorization`, `iommu_dma_protection`, `security`; visibility of `boot_acl` depends on CM support.
  - `tb_domain_alloc()` allocates `struct tb`, ordered workqueue, control channel (`tb_ctl_alloc`), and device object.
  - `tb_domain_add()` starts ctl traffic, calls CM `driver_ready`, publishes the device, starts the CM, and configures runtime PM.
  - `tb_domain_remove()` stops CM and ctl traffic, flushes work, deinitializes CM, unregisters device.
  - Approval/auth helpers: `tb_domain_approve_switch*`, `tb_domain_disapprove_switch()`, `tb_domain_challenge_switch_key()`.
  - Path-disconnect helpers cover PCIe, XDomain, and “disconnect all”.
- Dependencies: Linux device model, runtime PM, bus registration, cryptographic HMAC helpers for secure connect, `tb_ctl`, `tb_xdomain`, `tb_nvm`, ACPI/debugfs init/exit routines.
- Integration role: central lifecycle shell around either firmware CM (`icm.c`) or software CM, plus public sysfs/user-facing policy hooks.
- Risks:
  - `pm_runtime_get_sync()` return values are not checked in the sysfs ACL paths.
  - Many operations are conditional on optional `cm_ops`; unsupported features return `-EPERM`/`-ENOTSUPP`, so callers must branch correctly.
  - Event handling correctness depends on CM callbacks holding consistent topology state under `tb->lock`.
- Study notes: this file is the architectural hub; follow it first to understand how NHI, CM, services, XDomains, and sysfs are stitched together.

## `sources/bpf-next/drivers/thunderbolt/eeprom.c`
- Purpose: implements legacy EEPROM/DROM access and parsing for Thunderbolt routers, including bit-banged EEPROM reads and DROM entry parsing.
- Important symbols/config:
  - `tb_eeprom_active()`, `tb_eeprom_transfer()`, `tb_eeprom_out()`, `tb_eeprom_in()` bit-bang the EEPROM control register interface.
  - `tb_eeprom_get_drom_offset()` reads DROM location from plug-events capability.
  - DROM layout structures: `tb_drom_header`, `tb_drom_entry_header`, generic/port/USB4 descriptor entry structs.
  - Read paths:
    - Host router: EFI property (`tb_drom_copy_efi()`), DMA/NVM (`tb_drom_copy_nvm()`), or USB4 proxy (`usb4_copy_drom()`).
    - Device router: bit-bang (`tb_drom_bit_bang()`) or USB4 proxy.
  - Parse paths: `tb_drom_parse_v1()`, `usb4_drom_parse()`, `tb_drom_parse_entries()`, plus generic/port entry handlers.
- Dependencies: switch config read/write helpers, `dma_port_flash_read()`, USB4 DROM helpers (`usb4_switch_drom_read`, `usb4_switch_read_uid`), CRC32C and custom CRC8, debugfs DROM blob support.
- Integration role: populates switch identity/metadata (`uid`, vendor/device IDs, vendor/device names, port linkage info) used by topology, policy, and user-visible state.
- Risks:
  - `tb_eeprom_read_n()` returns early on per-byte read failure without obviously disabling EEPROM access; the comment warns active mode must be disabled after use.
  - UID is read via unaligned cast `*(u64 *)(data + 1)`.
  - CRC32 mismatches are warnings, not hard failures; topology metadata may still be accepted from suspect DROMs.
- Study notes: this file mixes transport, caching, and parsing. Split study into “how bytes are fetched” and “how DROM entries mutate `tb_switch`”.

## `sources/bpf-next/drivers/thunderbolt/icm.c`
- Purpose: firmware-based connection manager implementation for multiple Intel Thunderbolt/USB4 generations (Falcon Ridge through Maple Ridge/TGL-era systems).
- Important symbols/config:
  - `struct icm` is the per-domain private state: request serialization, delayed rescan work, optional PCIe2CIO access, safe-mode/rpm/protocol capability flags, last USB4 NVM auth result, and generation-specific function table.
  - `icm_request()` is the generic ICM config-channel RPC path, using `tb_cfg_request_sync()` with multi-packet support via `icm_match()`/`icm_copy()`.
  - PCIe-to-CIO mailbox helpers (`pcie2cio_read/write`) support manual firmware bring-up and PHY/link reset on older hardware.
  - Device/XDomain event handlers (`icm_fr_*`, `icm_tr_*`, `icm_icl_*`) map firmware notifications into switch/XDomain object add/update/remove flows.
  - Driver-ready and secure-connect methods differ by generation (`icm_fr_driver_ready`, `icm_ar_driver_ready`, `icm_tr_driver_ready`, approval/key/challenge helpers).
  - USB4 switch proxy ops are implemented by `icm_usb4_switch_op()` and async NVM auth tracking.
  - `icm_probe()` selects `tb_cm_ops` and generation-specific callbacks from PCI IDs.
- Dependencies: `tb_domain_alloc`, `tb_ctl` config messaging, NHI mailbox commands, switch/XDomain alloc/add/remove helpers, PM runtime, PCI config space, crypto/HMAC logic indirectly via `domain.c`.
- Integration role: this is the firmware CM backend plugged into `domain.c`; it owns discovery, authorization, XDomain path approval, suspend/resume rescan, safe mode, boot ACL, and USB4 proxy ops when firmware is authoritative.
- Risks:
  - Event-driven topology repair is complex; stale switch/XDomain removal and resume-time readdressing are subtle and easy to regress.
  - `icm_request()` translates `res.err == 1` to `-EIO`; this assumes a special internal error convention from the cfg layer.
  - Runtime PM veto handling (`icm_veto_begin/end`) must stay balanced to avoid power-management leaks.
  - Some generation-specific paths depend on firmware timing and large polling windows; failures degrade to topology loss or timeouts.
- Study notes: read by hardware generation slices. First study common RPC/lifecycle helpers, then one ops family (`FR`, `TR`, `ICL`) end to end.

## `sources/bpf-next/drivers/thunderbolt/lc.c`
- Purpose: support for the Thunderbolt link controller (LC): port reset, port/XDomain configuration hints, sleep/wake configuration, xHCI routing, DP sink allocation, and force-power.
- Important symbols/config:
  - `tb_lc_read_uuid()` reads UUID fuse registers from LC capability.
  - `find_port_lc_cap()` derives per-port LC register window from the LC descriptor.
  - Port/link state operations: `tb_lc_reset_port()`, `tb_lc_configure_port()`, `tb_lc_unconfigure_port()`, `tb_lc_start_lane_initialization()`.
  - XDomain marking: `tb_lc_configure_xdomain()` / `tb_lc_unconfigure_xdomain()`.
  - Gen3-only helpers: USB plugged status, xHCI connect/disconnect, DP sink query/alloc/dealloc.
  - Power management hooks: `tb_lc_set_wake()`, `tb_lc_set_sleep()`, `tb_lc_force_power()`.
- Dependencies: switch/port config-space read/write helpers and LC register definitions from `tb.h`/related headers.
- Integration role: hardware-side state programming layer used by topology, PM, DP tunneling, and auth flows where LC state must reflect software routing decisions.
- Risks:
  - Many helpers silently no-op or return false on older generations; callers need to understand generation gating.
  - Sink allocation semantics are generation- and ownership-sensitive (`TB_LC_SNK_ALLOCATION_*`), so mismatched CM/firmware ownership could cause resource conflicts.
  - `tb_lc_unconfigure_*()` wrappers ignore return values from the underlying write helper.
- Study notes: map these helpers to switch generation rules; this file is mostly “policy translated into register bits”.

## `sources/bpf-next/drivers/thunderbolt/nhi.c`
- Purpose: PCI driver for the Native Host Interface, including DMA ring management, interrupt handling, mailbox commands, PM hooks, and CM selection/startup.
- Important symbols/config:
  - Ring infrastructure:
    - `struct ring_desc` layout is consumed from `nhi_regs.h`.
    - `tb_ring_alloc_tx()`, `tb_ring_alloc_rx()`, `tb_ring_start()`, `tb_ring_stop()`, `tb_ring_free()`, `__tb_ring_enqueue()`, `tb_ring_poll()`, `tb_ring_poll_complete()`.
    - `ring_work()` advances descriptors and invokes frame callbacks.
  - Interrupt handling:
    - MSI-X per-ring path via `ring_request_msix()` / `ring_msix()`.
    - Single MSI fallback via `nhi_interrupt_work()` scanning notify bitmaps.
    - Quirks `QUIRK_AUTO_CLEAR_INT` and `QUIRK_E2E` adjust interrupt clearing and E2E flow control behavior.
  - Mailbox helpers: `nhi_mailbox_cmd()` and `nhi_mailbox_mode()`.
  - Probe/startup: `nhi_probe()` maps BAR0, detects hop count, checks quirks/IOMMU, optionally resets host router, initializes IRQs, DMA mask, selects CM (`icm_probe()` or `tb_probe()`), adds the domain, and enables runtime PM.
  - PM/shutdown: suspend/resume/noirq, runtime PM, and `nhi_shutdown()`.
- Dependencies: PCI core, DMA API, PM runtime, `tb_domain_*`, `icm_probe`, ACPI-native detection, `nhi_regs.h`, device properties (`IMR_VALID`, `WAKE_SUPPORTED`).
- Integration role: this is the hardware entrypoint of the subsystem. All control traffic, DMA rings, and CM startup flow through here.
- Risks:
  - Ring lifecycle has tight ordering requirements: stop before free, no callback-time free/stop, and no concurrent start/stop.
  - `tb_nvm_write_data()` callers ultimately depend on the DMA ring and interrupt stack behaving correctly under suspend/runtime PM.
  - Host reset is module-param controlled and may affect topology bring-up assumptions.
  - The IOMMU protection heuristic is explicitly approximate; it infers platform protection from any qualifying external-facing port on the segment.
- Study notes: if you need the data plane, start with ring allocation/start/interrupt/stop; if you need lifecycle, start with `nhi_probe()` and PM ops.

## `sources/bpf-next/drivers/thunderbolt/nhi.h`
- Purpose: NHI public declarations shared across the Thunderbolt core.
- Important symbols/config:
  - Firmware mode enum `nhi_fw_mode`.
  - Mailbox command enum `nhi_mailbox_cmd`.
  - `struct tb_nhi_ops` for platform-specific NHI hooks.
  - Large set of PCI device IDs covering Intel Thunderbolt 3/4/USB4 generations and related bridge IDs.
  - `PCI_CLASS_SERIAL_USB_USB4` class code.
- Dependencies: includes `linux/thunderbolt.h`; implementation hooks are in `nhi.c` and `nhi_ops.c`.
- Integration role: central identity/API header tying generic NHI code to device-specific ops and controller matching.
- Risks: the include guard name `DSL3510_H_` is legacy/misaligned with filename but functional.
- Study notes: useful as the authoritative list of hardware IDs supported in this subset.

## `sources/bpf-next/drivers/thunderbolt/nhi_ops.c`
- Purpose: Ice Lake and later NHI-specific power-management/force-power operations layered under the generic NHI driver.
- Important symbols/config:
  - `icl_nhi_force_power()` toggles VSEC force-power bits and waits for firmware readiness.
  - LC mailbox helpers: `icl_nhi_lc_mailbox_cmd()`, `icl_nhi_lc_mailbox_cmd_complete()`.
  - `icl_nhi_set_ltr()` programs LTR from VSEC max values.
  - Suspend/resume logic:
    - `icl_nhi_suspend()` powers down only when no downstream device is connected; for ICM cases it also issues `ICL_LC_PREPARE_FOR_RESET`.
    - `icl_nhi_suspend_noirq()` uses firmware-assisted `GO2SX` mailbox commands when suspending via firmware.
    - `icl_nhi_resume()` force-powers the controller and restores LTR.
  - `icl_nhi_ops` exports the hook table used by selected PCI IDs in `nhi.c`.
- Dependencies: PCI config VSEC register definitions from `nhi_regs.h`, suspend-state helpers, root switch/device topology from core Thunderbolt objects.
- Integration role: specialization layer for controllers where the host controller remains enumerated but firmware/runtime power must be explicitly managed.
- Risks:
  - Suspend behavior depends on `tb_switch_is_icm(tb->root_switch)` and child-device presence; wrong topology state could mis-handle power sequencing.
  - Firmware readiness polling uses fixed retry windows; slow firmware appears as `-ETIMEDOUT`.
- Study notes: pair with `nhi.c` PM callbacks and `nhi_regs.h` VSEC definitions.

## `sources/bpf-next/drivers/thunderbolt/nhi_regs.h`
- Purpose: hardware ABI header for NHI BAR/VSEC register layout and ring descriptor format.
- Important symbols/config:
  - `enum ring_flags` encodes DMA ring control bits.
  - `struct ring_desc` is the hardware descriptor ABI.
  - BAR register ranges for TX/RX rings, options, notify/interrupt masks, throttling, vector allocation, caps, reset, mailbox, firmware status.
  - VSEC register offsets for ICL-era firmware ready/UUID/LTR/mailbox/force-power handling.
  - `enum icl_lc_mailbox_cmd` defines LC mailbox commands.
- Dependencies: used extensively by `nhi.c`, `nhi_ops.c`, and older firmware-start paths in `icm.c`.
- Integration role: authoritative binary-tooling contract between driver and host controller hardware/firmware.
- Risks: bitfield-heavy structures/macros assume hardware-defined packing and endian expectations; callers rely on exact layout.
- Study notes: treat this as the ABI map when reverse-reading register accesses in `nhi.c`/`nhi_ops.c`.

## `sources/bpf-next/drivers/thunderbolt/nvm.c`
- Purpose: common NVM management layer for routers and retimers: version parsing, image validation, nvram/nvmem registration, buffered writes, and generic block read/write helpers.
- Important symbols/config:
  - Global bounds: `NVM_MIN_SIZE`, `NVM_MAX_SIZE`, block chunk `NVM_DATA_DWORDS`.
  - Vendor dispatch:
    - `struct tb_nvm_vendor_ops` with `read_version`, `validate`, `write_headers`.
    - Switch vendor table covers Intel/ASMedia; retimer table covers Intel.
  - Intel switch logic:
    - `intel_switch_nvm_version()` calculates active region size and parses version.
    - `intel_switch_nvm_validate()` checks FARB/header placement, alignment, digital section size, and device ID match; safe mode relaxes device check.
    - `intel_switch_nvm_write_headers()` writes CSS headers first for pre-gen3.
  - ASMedia switch version parsing and Intel retimer validation/version parsing.
  - Public APIs: `tb_nvm_alloc/free`, `tb_nvm_read_version`, `tb_nvm_validate`, `tb_nvm_write_headers`, `tb_nvm_add_active`, `tb_nvm_add_non_active`, `tb_nvm_write_buf`, `tb_nvm_read_data`, `tb_nvm_write_data`.
- Dependencies: NVMem framework, IDA, switch/retimer flash read APIs, `dma_port_flash_write()` for Intel header writes.
- Integration role: abstraction layer above raw flash transports and below user-visible NVMem devices / firmware update flows.
- Risks:
  - `tb_nvm_write_data()` copies only `nbytes` into `data + offset` without zero-initializing the local stack buffer; unaligned partial writes may carry stale bytes unless callers naturally write full words.
  - Validation is vendor-specific and conservative; unsupported vendor IDs disable firmware upgrade with `-EOPNOTSUPP`.
  - Safe-mode behavior changes active-region assumptions.
- Study notes: split into three concerns: vendor dispatch, NVMem registration, generic chunked flash I/O helpers.

## `sources/bpf-next/drivers/thunderbolt/path.c`
- Purpose: builds, discovers, activates, deactivates, and frees Thunderbolt path/tunnel hop chains.
- Important symbols/config:
  - Discovery helpers: `tb_path_find_dst_port()`, `tb_path_find_src_hopid()`, `tb_path_discover()`.
  - Allocation helper: `tb_path_alloc()` reserves in/out HopIDs across the route, considering dual-link and bonding behavior.
  - Lifecycle: `tb_path_activate()`, `tb_path_deactivate()`, `tb_path_free()`.
  - Internal teardown helpers also clear flow control and deallocate non-flow-controlled credits.
  - Utility queries: `tb_path_is_invalid()`, `tb_path_port_on_path()`.
- Dependencies: hop config-space ABI (`tb_regs_hop`), port HopID alloc/release helpers, NFC credit APIs, path-walking helpers/macros from `tb.h`.
- Integration role: core tunnel programming substrate used by higher-level PCIe/DP/USB/XDomain path builders.
- Risks:
  - Activation/deactivation is multi-hop and partially rollback-capable, but failures can still leave hardware in mixed state if a mid-sequence write fails or a device disappears.
  - Discovery intentionally accepts incomplete paths; callers must validate endpoints before trusting the result.
  - Flow-control clearing is generation-sensitive and only partially applied for USB4 protocol adapters.
- Study notes: understanding `tb_path_hop` fields and the reverse-order activation strategy is key; this file encodes the routing model.

## `sources/bpf-next/drivers/thunderbolt/property.c`
- Purpose: parser/formatter/manipulation library for Thunderbolt XDomain property directories.
- Important symbols/config:
  - On-wire structures: `tb_property_entry`, `tb_property_rootdir_entry`, `tb_property_dir_entry`; magic `TB_PROPERTY_ROOTDIR_MAGIC`.
  - Parsing pipeline: `tb_property_parse_dir()` -> `__tb_property_parse_dir()` -> `tb_property_parse()`.
  - Formatting pipeline: `tb_property_format_dir()` -> `__tb_property_format_dir()`, with recursive directory and data payload packing.
  - CRUD/copy helpers: `tb_property_create_dir`, `tb_property_free_dir`, `tb_property_copy_dir`, `tb_property_add_immediate/data/text/dir`, `tb_property_remove`, `tb_property_find`, `tb_property_get_next`.
  - Byte-order conversion is dword-based via `be32_to_cpu_array`/`cpu_to_be32_array`.
- Dependencies: UUID helpers, list management, Thunderbolt property type definitions from public headers.
- Integration role: serialization layer for service/property discovery across XDomain links; also used by `dma_test.c` to publish a property directory.
- Risks:
  - `tb_property_remove()` only `kfree()`s the property and does not free type-specific payloads/directories, unlike `tb_property_free()`, so removal of non-immediate properties leaks memory.
  - `tb_property_add_dir()` does not explicitly set `property->length`; formatting later recomputes it, but the in-memory object itself lacks that metadata.
  - Parser accepts unknown types by downgrading to `TB_PROPERTY_TYPE_UNKNOWN`.
- Study notes: this is a small serialization framework; the recursive block layout comment is the key guide for the formatter.

## `sources/bpf-next/drivers/thunderbolt/quirks.c`
- Purpose: applies model/vendor-specific switch/router quirks after identification.
- Important symbols/config:
  - Hook implementations:
    - `quirk_force_power_link()`
    - `quirk_dp_credit_allocation()`
    - `quirk_clx_disable()`
    - `quirk_usb3_maximum_bandwidth()`
    - `quirk_block_rpm_in_redrive()`
  - `struct tb_quirk` matches on hardware vendor/device IDs and/or DROM vendor/device IDs.
  - `tb_quirks[]` covers Dell WD19TB, Intel Titan/Goshen/Barlow Ridge, Intel ADL/RPL/MTL hosts, and AMD Yellow Carp/Pink Sardine.
  - `tb_check_quirks()` walks the table and executes all matching hooks.
- Dependencies: switch identification fields (`config.vendor_id`, `config.device_id`, parsed `vendor`/`device`), constants from `tb.h` and `nhi.h`.
- Integration role: late policy patch-up layer to compensate for known firmware/hardware bugs affecting CLx, DP credits, USB3 bandwidth, force-power, and runtime PM.
- Risks:
  - Matching is additive; multiple quirks can apply to the same switch.
  - Some quirks depend on NVM version already being populated (`quirk_clx_disable`), so call ordering relative to DROM/NVM parsing matters.
- Study notes: short but important for behavior deltas; this file explains several non-obvious runtime policy deviations from nominal hardware behavior.
