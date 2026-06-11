## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_coresight.h`
- Purpose: static index enums for Goya debug/trace hardware blocks: STM, ETF, funnel, bus monitor, and SPMU.
- Important symbols: `enum goya_debug_*_regs_index` families define dense ordinal IDs with `*_FIRST`/`*_LAST` sentinels; names encode traced units such as DMA channels, MME blocks, TPCs, PCIe, PSOC, MMU.
- Dependencies/integration: header-only mapping layer likely consumed by debug/coresight code that keeps register tables indexed by these enums.
- Risks/study notes: correctness depends on external tables staying in exact enum order; no explicit counts beyond `LAST`, so insertions can silently break index-to-register mappings.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_fw_if.h`
- Purpose: small firmware interface constant set for Goya boot/interrupt layout.
- Important symbols: `GOYA_EVENT_QUEUE_MSIX_IDX`, `CPU_BOOT_ADDR`, SRAM/DDR FW offsets (`UBOOT_FW_OFFSET`, `LINUX_FW_OFFSET`), and `GOYA_PLL_FREQ_LOW`.
- Dependencies/integration: these constants define fixed ABI values between driver and device firmware/boot flow.
- Risks/study notes: all values are hard-coded hardware contracts; any platform variant mismatch would fail boot or IRQ routing with no type safety here.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_packets.h`
- Purpose: wire-format definitions for Goya command packets sent to hardware.
- Important symbols: `enum packet_id`, packet header ID shift/mask, common control-field masks (`EB`, `RB`, `MB`, opcode), and per-packet structs such as `packet_wreg32`, `packet_lin_dma`, `packet_cp_dma`.
- Dependencies/integration: depends on `<linux/types.h>` and little-endian integer types; forms the ABI between kernel packet validation/building code and firmware/hardware command processors.
- Risks/study notes: structs rely on exact layout and endianness; comments note kernel validates only the 8-byte header generically, so packet-specific consumers must match `packet_id` precisely.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_reg_map.h`
- Purpose: aliases PSOC scratchpad/global configuration registers into semantic firmware-driver mailbox names.
- Important symbols: `mmCPU_*`, `mmUPD_*`, version offsets, boot error/status registers, and command/status scratchpads.
- Dependencies/integration: depends on lower-level register definitions like `mmPSOC_GLOBAL_CONF_SCRATCHPAD_*`; used to decouple driver logic from raw scratchpad numbers.
- Risks/study notes: pure macro remapping means alias correctness is only as good as the underlying generated register map; overlapping reuse would be invisible here.

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_general.h`
- Purpose: common MMU geometry/constants shared across Habanalabs MMU implementations.
- Important symbols: page shift/size macros, PTE flag masks (`PAGE_PRESENT_MASK`, `SWAP_OUT_MASK`, `LAST_MASK`, `FLAGS_MASK`), hop architecture depths, `HOP_PHYS_ADDR_MASK`, `HL_PTE_SIZE`, 512-entry table sizing, `enum mmu_hop_num`.
- Dependencies/integration: assumes `u64`, `MAX_ASID`, and `_BITUL` exist from included kernel context; used by MMU table builders and walkers.
- Risks/study notes: many masks are magic hardware values; `HOP0_512_PTE_TABLES_TOTAL_SIZE` depends on external `MAX_ASID`, so the real memory footprint is hidden from this header alone.

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v1_0.h`
- Purpose: address-bit slicing for MMU v1.0.
- Important symbols: `MMU_V1_0_HOP{0..4}_MASK/SHIFT` plus register offsets `MMU_HOP0_PA43_12`, `MMU_HOP0_PA49_44`, `MMU_ASID_BUSY`.
- Dependencies/integration: layered on top of generic MMU code to decode virtual addresses and program hardware root-table registers.
- Risks/study notes: fixed 5-hop layout is hardware-specific; any consumer must pair masks and shifts exactly.

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v1_1.h`
- Purpose: MMU v1.1 variant of v1.0 address decomposition and programming registers.
- Important symbols: same hop masks/shifts as v1.0, but register offsets renamed to `MMU_ASID`, `MMU_HOP0_PA43_12`, `MMU_HOP0_PA49_44`, `MMU_BUSY`.
- Dependencies/integration: supports a hardware revision where traversal geometry stayed constant but MMIO programming addresses changed.
- Risks/study notes: superficially similar to v1.0; mixing the wrong register set would misprogram the MMU despite identical address slicing.

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v2_0.h`
- Purpose: MMU v2.0 address slicing for both 4K and 64K page modes, plus a `DHOP` scheme.
- Important symbols: `HOP{0..5}_MASK/SHIFT_{4K,64K}`, `DHOP{0..4}_MASK/SHIFT`.
- Dependencies/integration: consumed by v2 MMU code that selects hop extraction by page size and perhaps distinct DMA/dedicated-hop traversal.
- Risks/study notes: dual page-size support increases chance of selecting the wrong mask family; `DHOP4` is custom rather than derived from `HOP*_4K`.

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/pci/pci_general.h`
- Purpose: generic PCI config-space sideband access definitions and revision IDs.
- Important symbols: ELBI config-space MMIO offsets, control/status bits, and `enum hl_revision_id`.
- Dependencies/integration: likely used by low-level PCI-side register access code before or alongside normal PCI config ops.
- Risks/study notes: manual status polling via `PCI_CONFIG_ELBI_STS_MASK` is error-prone; revision IDs are an ABI contract for feature gating elsewhere.

## `sources/bpf-next/drivers/accel/ivpu/Kconfig`
- Purpose: build-time configuration for the Intel NPU DRM accelerator driver.
- Important symbols/configuration: `DRM_ACCEL_IVPU` depends on `DRM_ACCEL`, `X86_64`, `PCI`, `PCI_MSI`; selects `FW_LOADER`, `DRM_GEM_SHMEM_HELPER`, `GENERIC_ALLOCATOR`, `WANT_DEV_COREDUMP`. `DRM_ACCEL_IVPU_DEBUG` enables stronger debug behavior and unsafe module params.
- Dependencies/integration: drives whether `intel_vpu` is built and whether debug-only code paths/module params are compiled.
- Risks/study notes: debug mode explicitly exposes unsafe knobs; help text constrains intended hardware generations but enforcement is elsewhere.

## `sources/bpf-next/drivers/accel/ivpu/Makefile`
- Purpose: object composition for the `intel_vpu` module.
- Important symbols/configuration: lists core objects, optional `ivpu_debugfs.o` and `ivpu_coredump.o`, `obj-$(CONFIG_DRM_ACCEL_IVPU) += intel_vpu.o`, `subdir-ccflags-$(CONFIG_DRM_ACCEL_IVPU_DEBUG) += -DDEBUG`, and a per-file include override for `ivpu_trace_points.o`.
- Dependencies/integration: mirrors Kconfig feature switches into concrete module contents.
- Risks/study notes: object list is the authoritative integration map for this subset; feature-gated files must keep stub headers in sync with these conditionals.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_coredump.c`
- Purpose: create a devcoredump snapshot after firmware/boot failures.
- Important symbols: `CRASH_DUMP_HEADER`, `CRASH_DUMP_HEADERS_SIZE`, `ivpu_dev_coredump()`.
- Dependencies/integration: depends on `ivpu_fw_log_print()`, firmware version string, and BO sizes/CPU mappings for critical and verbose FW logs; called from boot failure path in `ivpu_drv.c`.
- Risks/study notes: allocates `4K + FW_VERSION_HEADER_SIZE + log buffer sizes` via `vmalloc`; dump content size depends on configured verbose log buffer and can be large. It emits only `pi.offset`, so truncation is governed by printer output, not raw allocation.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_coredump.h`
- Purpose: coredump API with build-time fallback.
- Important symbols: `ivpu_dev_coredump()` prototype and the `#ifdef CONFIG_DEV_COREDUMP` stub implementation.
- Dependencies/integration: fallback path uses `drm_info_printer()` and `ivpu_fw_log_print()` so debug visibility remains even without devcoredump support.
- Risks/study notes: behavior differs materially by config: full dump vs log-only printing.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_debugfs.c`
- Purpose: debugfs surface for runtime inspection and test hooks.
- Important symbols: debugfs show functions for BO list, FW metadata, trace config, boot mode, reset/firewall counters; writable controls for `dvfs_mode`, `fw_dyndbg`, log mark-read, profiling frequency, FW trace masks/level, forced recovery, engine reset/resume, DCT, and scheduler priority bands.
- Dependencies/integration: ties together `ivpu_fw`, `ivpu_jsm_msg`, `ivpu_pm`, `ivpu_hw`, GEM BO listing, DRM debugfs, PCI function reset, and optional fault injection.
- Risks/study notes: several write handlers mutate in-memory config before or without robust validation; some actions trigger `pci_try_reset_function()`. `fw_trace_config_show()` explicitly uses cached `vdev->fw` values because firmware GET_CONFIG is not working yet, so reads may not reflect hardware truth.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_debugfs.h`
- Purpose: exported debugfs init hook with `CONFIG_DEBUG_FS` stub.
- Important symbols: `ivpu_debugfs_init(struct ivpu_device *vdev)`.
- Dependencies/integration: keeps callers unconditional while removing code when debugfs is disabled.
- Risks/study notes: no-op stub means probe still succeeds without debugfs; consumers must not expect entries to exist.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_drv.c`
- Purpose: top-level driver implementation: module params, DRM file lifecycle, IOCTL table, boot/shutdown sequencing, PCI probe/remove, IRQ setup, and device bring-up/teardown.
- Important symbols: module params (`dbg_mask`, `pll_*_ratio`, `sched_mode`, `disable_mmu_cont_pages`, `force_snoop`), user-limit tracking, `ivpu_open()/ivpu_postclose()`, `ivpu_get_param_ioctl()`, `ivpu_boot()/ivpu_shutdown()`, `ivpu_dev_init()/ivpu_dev_fini()`, PCI ID table, and `module_pci_driver`.
- Dependencies/integration: central coordinator over FW, MMU, IPC, PM, GEM, jobs, sysfs, debugfs, and hardware layers; exposes UAPI via DRM ioctl descriptors.
- Risks/study notes: teardown order is intricate and intentionally flushes IRQ/recovery/context work before power-down. `ivpu_wait_for_ready()` spins on boot IPC with timeout and special-cases `IVPU_TEST_MODE_FW_TEST`. File-private lifetime is refcounted to let userspace close FDs while work is still in flight.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_drv.h`
- Purpose: core driver-wide types, constants, debug macros, feature/workaround flags, and helper inlines.
- Important symbols: PCI IDs, hardware generation IDs, SSID/doorbell/cmdq ranges, debug bitmask flags, `struct ivpu_device`, `struct ivpu_file_priv`, `struct ivpu_user_limits`, test mode bits, generation helpers `ivpu_hw_ip_gen()` / `ivpu_hw_btrs_gen()`.
- Dependencies/integration: included nearly everywhere; encodes the object graph linking DRM, MMU, FW, IPC, PM, and hardware subsystems.
- Risks/study notes: generation helpers `dump_stack()` and log on unknown device IDs instead of failing fast. `ivpu_warn_ratelimited` expands to `drm_err_ratelimited`, not `drm_warn_ratelimited`.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_fw.c`
- Purpose: firmware discovery, compatibility checks, address-range validation, memory object setup, image loading, workaround derivation, and boot-parameter population.
- Important symbols: firmware file table `fw_names[]`, API compatibility helpers/macros, `ivpu_fw_parse()`, `ivpu_fw_mem_init()`, `ivpu_fw_load()`, `ivpu_fw_boot_params_setup()`, scheduler-mode selection, preemption-buffer parsing, and workaround init for `disable_d0i3_msg`.
- Dependencies/integration: depends on firmware header/boot ABI (`vpu_boot_api.h`), HW ranges and telemetry data, GEM BO creation, MMU RO mapping, IPC buffers, PM timestamps, and driver module params.
- Risks/study notes: this file is a major ABI gatekeeper. It rejects bad header versions, out-of-range load addresses, invalid entry points, oversize SHAVE NN firmware, and incompatible API majors. Warm boot updates only variable boot params; cold boot rebuilds the full structure.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_fw.h`
- Purpose: firmware state container and small FW helper API.
- Important symbols: `struct ivpu_fw_info` with BOs, runtime addresses, version, boot modes, trace config, preemption buffer sizes, RO section, scheduler mode, heartbeat; inline helpers `ivpu_fw_is_warm_boot()` and `ivpu_fw_preempt_buf_size()`.
- Dependencies/integration: shared state passed between FW parser/loader, boot logic, debugfs, coredump, and IPC/JSM layers.
- Risks/study notes: many fields mirror firmware header values directly; callers must treat them as validated only after `ivpu_fw_init()`.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_fw_log.c`
- Purpose: parse firmware tracing buffers stored in BOs and render unread/all messages.
- Important symbols: module param `ivpu_fw_log_level`, `fw_log_from_bo()`, `fw_log_print_buffer()`, `ivpu_fw_log_print()`, `ivpu_fw_log_mark_read()`, `ivpu_fw_log_reset()`.
- Dependencies/integration: depends on tracing-buffer layout from `vpu_boot_api.h`, BO CPU mappings, and DRM printers; used by coredump, debugfs, and fallback error reporting.
- Risks/study notes: buffer parsing is defensive around canary/header/size but still trusts in-memory firmware-written structures after basic checks. Output sanitizes to printable/control characters and manages wraparound with `read_index`/`wrap_count`.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_fw_log.h`
- Purpose: public FW log levels, buffer sizes, and function declarations.
- Important symbols: log level constants, verbose/critical BO sizes, `ivpu_fw_log_level`.
- Dependencies/integration: sizes feed FW memory allocation in `ivpu_fw.c`; API is used by coredump/debugfs/error paths.
- Risks/study notes: log buffer sizing materially affects memory use and coredump size.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_gem.c`
- Purpose: DRM GEM-shmem BO implementation for the NPU, including VPU address allocation, MMU binding, import/export restrictions, BO ioctls, and debug listing.
- Important symbols: `struct drm_gem_object_funcs ivpu_gem_funcs`, `ivpu_bo_bind()`, `ivpu_bo_alloc_vpu_addr()`, `ivpu_bo_unbind_all_bos_from_context()`, `ivpu_gem_prime_import()`, `ivpu_bo_create*_...`, `ivpu_bo_wait_ioctl()`, `ivpu_bo_list()`.
- Dependencies/integration: bridges DRM shmem/imported dma-bufs with ivpu MMU contexts/ranges and driver BO tracking list.
- Risks/study notes: BOs are mapped into both IOMMU and device MMU; lifetime and locking use `dma_resv`, xarray/MMU bookkeeping, and global BO list traversal. `prime_handle_to_fd` re-export is blocked in `ivpu_drv.c`, complementing import behavior here.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_gem.h`
- Purpose: BO type definition and helper API.
- Important symbols: `struct ivpu_bo`, creation/bind/unbind/ioctl APIs, helpers for VPU/CPU address translation, snoop/read-only/mappable checks.
- Dependencies/integration: shared by FW, IPC, MMU, and ioctl code.
- Risks/study notes: `cpu_to_vpu_addr()` returns `u32` while `bo->vpu_addr` is `u64`; safe use depends on the actual address space exposed to callers here.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_gem_userptr.c`
- Purpose: create IVPU BOs backed by pinned userspace pages via an internal exported dma-buf.
- Important symbols: custom `dma_buf_ops`, `ivpu_create_userptr_dmabuf()`, `ivpu_bo_create_from_userptr()`, `ivpu_bo_create_from_userptr_ioctl()`.
- Dependencies/integration: uses `pin_user_pages_fast`, sg-table construction, dma-buf export/import, then reuses the normal GEM prime import path.
- Risks/study notes: long-term pinning (`FOLL_LONGTERM`) is high impact. No capability gate is visible in this file despite including `<linux/capability.h>`. Correctness depends on page-aligned user pointers/sizes and the imported BO open path assigning a VPU address later.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw.c`
- Purpose: hardware-level orchestration above buttress/IP sublayers: platform detection, workaround and timeout setup, address-range setup, power up/down/reset, boot FW, IRQ handler dispatch, and ECC/MCA detection.
- Important symbols: `platform_init()`, `wa_init()`, `timeouts_init()`, `memory_ranges_init()`, `ivpu_hw_power_up()`, `ivpu_hw_power_down()`, `ivpu_hw_boot_fw()`, `ivpu_irq_handlers_init()`, `ivpu_hw_irq_handler()`, `ivpu_hw_uses_ecc_mca_signal()`.
- Dependencies/integration: combines `ivpu_hw_btrs*`, `ivpu_hw_ip*`, PM runtime timestamps, and test-mode/workaround knobs from `ivpu_drv.h`.
- Risks/study notes: address maps differ sharply between 37xx and later parts. Power transitions interleave D0i3, workpoint control, host SS setup, AXI/NOC enablement, and IP boot; ordering is critical.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw.h`
- Purpose: public hardware-subsystem state and wrapper API.
- Important symbols: `struct ivpu_addr_range`, `struct ivpu_hw_info` with MMIO ranges, PLL values, HWS priority-band tunables, fuse/SKU/config, and firewall IRQ counter; inline wrappers for buttress/IP helpers.
- Dependencies/integration: shared state holder for `ivpu_hw.c`, FW boot-param generation, debugfs, and other subsystems.
- Risks/study notes: `ivpu_hw_range_size()` treats `end` as exclusive; all range validation code must match that convention.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_37xx_reg.h`
- Purpose: register offsets and field masks for 37xx IP blocks.
- Important symbols: host SS CPR/NOC/ICB/IPC/AON registers, CPU SS watchdog/perf timer/doorbell registers, host interface TCU/TBU controls.
- Dependencies/integration: used by hardware IP code via `REG*` macros and by higher-level init/IRQ/boot routines.
- Risks/study notes: this is a raw register contract; naming distinguishes 37xx-specific semantics like `MSS_CPU` and `LOADING_ADDRESS_LO`.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_40xx_reg.h`
- Purpose: register offsets and field masks for 40xx and some later-generation compatible IP blocks.
- Important symbols: host SS clock/reset/NOC/ICB/AON/power-island settings, verification address register, CPU SS NOC/IPC/doorbell/perf timer, and some 50xx-specific delay/fabric override registers.
- Dependencies/integration: consumed by IP power/boot/IRQ logic for 40xx/50xx/60xx paths.
- Risks/study notes: this header mixes 40xx and 50xx symbols; consumers must gate by generation explicitly.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs.c`
- Purpose: buttress-controller implementation: PLL/workpoint management, D0i3, IP reset, frequency discovery, interrupt handling, DCT mailbox support, telemetry access, and failure diagnostics.
- Important symbols: IRQ masks, PLL ratio/frequency math, `ivpu_hw_btrs_freq_ratios_init()`, `ivpu_hw_btrs_wp_drive()`, `ivpu_hw_btrs_d0i3_*()`, `ivpu_hw_btrs_ip_reset()`, IRQ handlers for MTL/LNL, DCT getters/setters, telemetry getters, interrupt mask control.
- Dependencies/integration: uses generation-specific register headers plus common register-I/O helpers; invoked from top-level HW/PM/IRQ code.
- Risks/study notes: several flows are generation-divergent. Recovery is triggered on ATS/UFI/CFI/IMR errors. `diagnose_failure_lnl()` reads `VPU_HW_BTRS_MTL_INTERRUPT_STAT` when masking for LNL, which is visibly suspicious in this file.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs.h`
- Purpose: buttress public API and shared constants.
- Important symbols: profiling-frequency constants, DCT defaults, and declarations for workpoint, D0i3, reset, IRQ, telemetry, diagnosis, and platform APIs.
- Dependencies/integration: included by HW/FW/PM code and re-exports register headers plus `ivpu_hw_reg_io.h`.
- Risks/study notes: broad include surface makes it a central coupling point for low-level register code.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs_lnl_reg.h`
- Purpose: LNL-generation buttress MMIO register/field definitions.
- Important symbols: interrupt/error logs, PCODE mailbox shadow/status, workpoint payloads/command, PLL/CDYN/fuse registers, `VPU_STATUS`, IP reset, D0I3 control, telemetry.
- Dependencies/integration: consumed by `ivpu_hw_btrs.c` through `REG_*` helpers.
- Risks/study notes: many operations in `ivpu_hw_btrs.c` depend on individual field masks here for polling and logging; any mismatch would break recovery/state transitions.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs_mtl_reg.h`
- Purpose: MTL-generation buttress MMIO register/field definitions.
- Important symbols: interrupt status, workpoint payloads/command, current PLL, fuses, local/global interrupt masks, `VPU_STATUS`, D0I3/IP reset, telemetry, ATS/UFI error logs.
- Dependencies/integration: MTL path in `ivpu_hw_btrs.c`.
- Risks/study notes: unlike LNL, frequency and config semantics differ and include explicit PLL lock polling.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_ip.c`
- Purpose: direct NPU IP block control: host subsystem setup, idle generation, power island bring-up, AXI/TOP NOC enablement, snoop/MMU override programming, SoC CPU boot, watchdog disable, IPC FIFO access, IRQ enable/disable/dispatch, doorbell write, and failure diagnostics.
- Important symbols: generation-specific qreqn/qacceptn/qdeny checks, `ivpu_hw_ip_host_ss_configure()`, `ivpu_hw_ip_pwr_domain_enable()`, `ivpu_hw_ip_snoop_disable()`, `ivpu_hw_ip_tbu_mmu_enable()`, `ivpu_hw_ip_soc_cpu_boot()`, `ivpu_hw_ip_irq_handler_{37xx,40xx}()`, `ivpu_hw_ip_db_set()`.
- Dependencies/integration: depends on both register headers, FW boot mode/entry point, MMU/IPC/PM hooks, and shared reg I/O macros.
- Risks/study notes: sequencing is delicate. This file contains visibly swapped helpers: `pwr_island_drive_37xx()` reads/writes 40xx registers and `pwr_island_drive_40xx()` uses 37xx registers, which is a clear code-reading hotspot.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_ip.h`
- Purpose: public interface for IP-block controls and IRQ helpers.
- Important symbols: declarations for host SS config, power/NOC enable, CPU boot, snoop/MMU setup, watchdog disable, IPC register access, IRQ clear/enable/disable, and 50xx fabric request override hooks.
- Dependencies/integration: called by `ivpu_hw.c`, IPC, and boot paths.
- Risks/study notes: header declares `ivpu_hw_ip_fabric_req_override_enable_50xx()` / `_disable_50xx()` but no implementation is visible in the provided subset.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_reg_io.h`
- Purpose: common register I/O, field manipulation, and polling helpers with debug tracing.
- Important symbols: `REGB_*`/`REGV_*` access macros, `REG_*` bitfield helpers, `*_POLL_FLD`, `ivpu_hw_reg_poll_fld()`, and inline read/write wrappers.
- Dependencies/integration: foundational utility used throughout buttress/IP code; integrates optional fault injection via `ivpu_hw_failure`.
- Risks/study notes: polling uses `read_poll_timeout` with a fixed `REG_POLL_SLEEP_US`; debug traces include symbolic register names, making this a key observability layer.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_ipc.c`
- Purpose: shared-memory IPC transport between host driver and firmware, including TX buffer allocation, RX dispatch, synchronous/asynchronous consumer model, timeout handling, and recovery escalation.
- Important symbols: `struct ivpu_ipc_tx_buf`, `ivpu_ipc_consumer_add/del()`, `ivpu_ipc_send()`, `ivpu_ipc_receive()`, `ivpu_ipc_send_receive[_internal]()`, `ivpu_ipc_irq_handler()`, `ivpu_ipc_irq_work_fn()`, `ivpu_ipc_init()/enable()/disable()/reset()`.
- Dependencies/integration: uses global BOs for TX/RX rings, a `gen_pool` for TX suballocation, IPC register access via `ivpu_hw`, runtime PM wrappers, JSM message ABI, and recovery via `ivpu_pm_trigger_recovery()`.
- Risks/study notes: RX handler must drain the hardware FIFO fully to re-arm interrupts. Matching is by channel and, for JSM, `request_id`. Sync timeouts trigger a heartbeat query before scheduling recovery, which is a notable failure-diagnosis strategy.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_ipc.h`
- Purpose: IPC protocol and state definitions.
- Important symbols: boot channel/data magic (`IVPU_IPC_CHAN_BOOT_MSG`, `IVPU_IPC_BOOT_MSG_DATA_ADDR`), alignment/status constants, `struct ivpu_ipc_hdr`, consumer/RX message/state structs, and transport API declarations.
- Dependencies/integration: shared contract between IRQ path, JSM request helpers, boot wait loop, and firmware-shared memory layout.
- Risks/study notes: `struct ivpu_ipc_hdr` is `__packed __aligned(IVPU_IPC_ALIGNMENT)`, so both layout and alignment are part of the firmware ABI.
