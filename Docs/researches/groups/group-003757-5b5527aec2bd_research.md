## `sources/bpf-next/include/linux/firmware/qcom/qcom_qseecom.h`
- Purpose: public header for Qualcomm SEE/QSEECOM client devices. It exposes the client wrapper type and a convenience send helper for talking to a loaded secure app.
- Important symbols: `struct qseecom_client` embeds `struct auxiliary_device` plus `app_id`; `qcom_qseecom_app_send()` forwards to `qcom_scm_qseecom_app_send(client->app_id, ...)`.
- Dependencies/config: includes `auxiliary_bus.h`, DMA types, and `qcom_scm.h`; request/response buffers are documented as TrustZone/TZ memory.
- Integration role: sits above SCM transport, giving auxiliary child drivers an app-scoped API instead of raw SCM app IDs.
- Risks: helper does no validation of `client`, sizes, or memory provenance; misuse of non-TZ DMA buffers will fail in lower layers or violate secure-world expectations.
- Study notes: this file is API-thin; real behavior lives in SCM/QSEECOM implementation and the auxiliary-device registration path.

## `sources/bpf-next/include/linux/firmware/qcom/qcom_scm.h`
- Purpose: main Qualcomm SCM/secure monitor API surface for boot, PAS image auth, secure memory assignment, crypto/ICE, GPU secure config, QSEE app calls, and QTEE invocation.
- Important symbols/config:
  - Version and permission macros: `QCOM_SCM_VERSION()`, `QCOM_SCM_PERM_*`.
  - Core data types: `struct qcom_scm_pas_context`, `struct qcom_scm_vmperm`, `struct qcom_scm_hdcp_req`.
  - Feature families: PAS (`qcom_scm_pas_*`), secure IO/MMU/video assignment, OCMEM, ICE key APIs, HDCP, LMH, SHM bridge, QSEECOM, QTEE.
  - `#ifdef CONFIG_QCOM_QSEECOM` gates QSEE APIs, with `-EINVAL` stubs otherwise.
- Dependencies: Linux error/types/cpumask plus DT binding constants from `<dt-bindings/firmware/qcom,scm.h>`.
- Integration role: central firmware abstraction used by many Qualcomm drivers; this header is effectively the contract between device drivers and secure-world services.
- Risks: large API breadth means callers must know secure-world ABI details exactly; incorrect PAS memory ranges, VM permissions, or key sizes are high-impact. Stubbed-out configs return runtime errors rather than compile failures.
- Study notes: useful to cluster by subsystem rather than scan linearly; QSEECOM/TZ memory pieces connect directly to `qcom_qseecom.h` and `qcom_tzmem.h`.

## `sources/bpf-next/include/linux/firmware/qcom/qcom_tzmem.h`
- Purpose: allocator API for TrustZone-accessible memory pools, with optional shared-memory bridge creation.
- Important symbols/config:
  - Growth policies: `enum qcom_tzmem_policy` with `STATIC`, `MULTIPLIER`, `ON_DEMAND`.
  - Pool config: `struct qcom_tzmem_pool_config`.
  - API: pool create/free, devm variant, `qcom_tzmem_alloc/free`, `qcom_tzmem_to_phys`.
  - Cleanup helper: `DEFINE_FREE(qcom_tzmem, ...)`.
  - `CONFIG_QCOM_TZMEM_MODE_SHMBRIDGE` gates bridge functions; stubs are no-ops/success otherwise.
- Dependencies: device model, GFP flags, cleanup helpers.
- Integration role: provides the “must be TZ memory” backing required by SCM/QSEE operations.
- Risks: pool growth policy and max size matter for secure-memory pressure; bridge stubs succeeding when disabled may hide missing functionality if callers assume a real handle was created.
- Study notes: the API is intentionally generic; ownership/lifetime patterns are important because allocations are just `void *` with physical translation done separately.

## `sources/bpf-next/include/linux/firmware/samsung/exynos-acpm-protocol.h`
- Purpose: front-door protocol header for Samsung Exynos ACPM firmware services, focused on DVFS and PMIC register access.
- Important symbols: operation tables `struct acpm_dvfs_ops`, `struct acpm_pmic_ops`, combined under `struct acpm_ops`; `struct acpm_handle` is just an ops carrier.
- Dependencies/config: uses forward declarations for `acpm_handle`, `device_node`, `device`; `devm_acpm_get_by_node()` exists only when `CONFIG_EXYNOS_ACPM_PROTOCOL` is enabled, otherwise returns `NULL`.
- Integration role: consumer drivers obtain a handle by DT node and dispatch through firmware-provided ops instead of hardcoding mailbox/register protocol.
- Risks: null-handle fallback on disabled config is easy to misuse if callers do not check for absence; PMIC APIs expose raw byte-level register semantics, so type/reg/chan arguments must match firmware expectations exactly.
- Study notes: this is an interface header, not an implementation; main thing to trace later is who fills `acpm_handle.ops`.

## `sources/bpf-next/include/linux/firmware/thead/thead,th1520-aon.h`
- Purpose: ABI header for T-Head TH1520 always-on (AON) RPC services covering PM, misc control, watchdog, sys, and low-power management.
- Important symbols/config:
  - Protocol constants: `AON_RPC_MSG_MAGIC`, `TH1520_AON_RPC_VERSION`, `TH1520_AON_RPC_MSG_NUM`.
  - Service/function enums: `th1520_aon_rpc_svc`, `*_func` enums per service.
  - Packed wire structs: `struct th1520_aon_rpc_msg_hdr`, `struct th1520_aon_rpc_ack_common`.
  - Bitfield-like macros over `hdr->svc`: `RPC_GET/SET_*`.
  - Public API: `th1520_aon_init/deinit`, `th1520_aon_call_rpc`, `th1520_aon_power_update`.
- Dependencies: device model, fixed-width integer types.
- Integration role: shared contract between kernel drivers and AON firmware transport implementation.
- Risks: `RPC_SET_*` macros use `|=` rather than clear-and-set, so callers must initialize header fields first or risk stale flag bits; packed/aligned wire structs are ABI-sensitive.
- Study notes: power island IDs and PM power mode constants are likely consumed by power-domain or watchdog drivers.

## `sources/bpf-next/include/linux/firmware/trusted_foundations.h`
- Purpose: support header for NVIDIA/ARM Trusted Foundations secure monitor integration and degraded-mode fallback when support is absent.
- Important symbols/config:
  - Power mode constants `TF_PM_MODE_*`.
  - Platform data `struct trusted_foundations_platform_data`.
  - Enabled path exports registration/query functions under `CONFIG_TRUSTED_FOUNDATIONS`.
  - Disabled path provides inline fallbacks that log errors, disable SMP/CPU PM/L2X0 secure writes, and force polling idle behavior.
- Dependencies: OF, CPU/SMP, printk/bug, outer cache APIs.
- Integration role: early platform/firmware hookup for systems whose boot/suspend CPU control must go through Trusted Foundations.
- Risks: disabled-config fallback is intentionally invasive and mutates global behavior (`setup_max_cpus = 0`, `outer_cache.write_sec`), so simply including this on unsupported kernels changes system capability.
- Study notes: this header mixes API with policy-heavy fallback behavior; the `of_register_trusted_foundations()` path is especially important during boot.

## `sources/bpf-next/include/linux/firmware/xlnx-event-manager.h`
- Purpose: registration API for Xilinx/AMD event-manager callbacks layered on ZynqMP firmware services.
- Important symbols: `event_cb_func_t`, `xlnx_register_event()`, `xlnx_unregister_event()`, payload constant `CB_MAX_PAYLOAD_SIZE`, event/node IDs like `EVENT_SUBSYSTEM_RESTART`, `PM_DEV_ACPU_0`.
- Dependencies/config: depends on `xlnx-zynqmp.h` enums such as `enum pm_api_cb_id`; gated by `CONFIG_XLNX_EVENT_MANAGER` with `-ENODEV` stubs when unreachable.
- Integration role: decouples event consumers from low-level PM notifier registration/dispatch.
- Risks: callback signature exposes raw `u32` payload words with no type safety; disabled-config stubs require callers to degrade gracefully.
- Study notes: look at this together with `zynqmp_pm_register_notifier()` in the base firmware header.

## `sources/bpf-next/include/linux/firmware/xlnx-zynqmp-crypto.h`
- Purpose: crypto/secure firmware API declarations for ZynqMP and Versal secure services, especially AES/SHA and feature-mapped device data.
- Important symbols/config:
  - `struct xlnx_feature` describes family/feature mapping.
  - XilSecure API IDs `XSECURE_API_AES_*`.
  - Functions for ZynqMP AES/SHA and Versal AES key/init/update/final operations.
  - `CONFIG_ZYNQMP_FIRMWARE` gating with `-ENODEV`/`ERR_PTR(-ENODEV)` stubs.
- Dependencies: implicitly relies on kernel integer and error macros via inclusion context; most users will include through `xlnx-zynqmp.h`.
- Integration role: specialized extension header for secure operations beyond generic PM control.
- Risks: firmware crypto interfaces are low-level and address-based (`u64 address`/parameter blocks), so caller memory layout must exactly match firmware ABI.
- Study notes: `xlnx_get_crypto_dev_data()` hints at per-family capability tables rather than a single fixed feature set.

## `sources/bpf-next/include/linux/firmware/xlnx-zynqmp-ufs.h`
- Purpose: small firmware API layer for ZynqMP UFS bring-up/calibration helpers.
- Important symbols: readiness checks `zynqmp_pm_is_mphy_tx_rx_config_ready()`, `zynqmp_pm_is_sram_init_done()`, control `zynqmp_pm_set_sram_bypass()`, calibration fetch `zynqmp_pm_get_ufs_calibration_values()`.
- Dependencies/config: `CONFIG_ZYNQMP_FIRMWARE` gated, with `-ENODEV` stubs.
- Integration role: narrow helper header likely consumed by UFS host driver code during PHY/SRAM init.
- Risks: boolean out-params are only meaningful on success; callers must not use stale values after `-ENODEV`/other failures.
- Study notes: included by the main ZynqMP firmware header, so it participates in the overall firmware API surface.

## `sources/bpf-next/include/linux/firmware/xlnx-zynqmp.h`
- Purpose: comprehensive firmware ABI header for Xilinx/AMD ZynqMP/Versal PM, reset, clock, notifier, pinctrl, secure register, loader, and shutdown services.
- Important symbols/config:
  - Version constants for PM/TZ and SiP service.
  - PM/TF-A command IDs, payload sizing constants, feature/family masks.
  - Major enums: `pm_module_id`, `pm_api_cb_id`, `pm_api_id`, `pm_ret_status`, `pm_ioctl_id`, `pm_query_id`, reset enums, shutdown/request enums, config enums.
  - Core structs: `struct zynqmp_pm_query_data`, `struct fpga-related family/feature IDs` via included headers.
  - Two varargs entry points: `zynqmp_pm_invoke_fn()` and `zynqmp_pm_invoke_fw_fn()`.
  - Massive `CONFIG_ZYNQMP_FIRMWARE`-gated API with inline `-ENODEV` fallbacks.
- Dependencies: includes `linux/err.h`, integer types, and subordinate crypto/UFS headers.
- Integration role: base contract for many platform drivers; higher-level helpers like the event manager build on these API IDs and notifier semantics.
- Risks: very wide API surface with many integer-coded enums; easy to mix node IDs, IOCTL IDs, and API IDs. Stubbed fallbacks preserve compileability but shift errors to runtime.
- Study notes: best read as protocol taxonomy. The header also shows platform scope creep: PM, secure services, FPGA loading, pinctrl, SD/GEM config all share one firmware channel.

## `sources/bpf-next/include/linux/fixp-arith.h`
- Purpose: simple fixed-point trig/interpolation helpers using a precomputed degree-based sine table.
- Important symbols:
  - `sin_table[]` for 0..90 degrees.
  - `__fixp_sin32()`, `fixp_sin32()`, `fixp_cos32()`.
  - 16-bit derived macros `fixp_sin16/cos16`.
  - Radian/interpolated variant `fixp_sin32_rad()` and `fixp_cos32_rad()`.
  - Generic `fixp_linear_interpolate()`.
- Dependencies: `BUG_ON`, `div_s64`, integer types.
- Integration role: lightweight math utility for kernel subsystems that cannot or should not use floating point.
- Risks: `fixp_sin32_rad()` takes `u32 radians` yet normalizes with signed-style modulo math; callers must supply sane nonzero `twopi`. `BUG_ON(twopi > 1 << 18)` enforces hard bounds rather than returning errors.
- Study notes: precision/overflow commentary is in the header; function design favors determinism and cheap integer math over generality.

## `sources/bpf-next/include/linux/flat.h`
- Purpose: definitions for uClinux flat-format executables, including current and legacy relocation formats.
- Important symbols/config:
  - `struct flat_hdr` with all header fields in network byte order.
  - Format/version macros `FLAT_VERSION`, `OLD_FLAT_VERSION`.
  - Flag bits `FLAT_FLAG_*`.
  - Legacy relocation union `flat_v2_reloc_t` with endian-sensitive bitfields.
- Dependencies: endian-aware integer types such as `__be32`.
- Integration role: ABI description consumed by binary loader/tooling for flat executables.
- Risks: network byte order and legacy bitfield layout make host-endian assumptions dangerous; the `#error` on unknown bitfield order shows this is architecture-sensitive.
- Study notes: comments explicitly freeze old-format evolution; newer users should prefer the v4-style header.

## `sources/bpf-next/include/linux/flex_proportions.h`
- Purpose: floating/flexible proportion accounting with global aging periods and per-CPU local event counters.
- Important symbols:
  - Precision constants `FPROP_FRAC_SHIFT`, `FPROP_FRAC_BASE`.
  - Global state `struct fprop_global` with `percpu_counter`, `period`, `seqcount_t`.
  - Local state `struct fprop_local_percpu` with its own counter, last-seen period, and raw spinlock.
  - APIs for init/destroy, period advancement, accumulation, max-fraction-limited accumulation, and fraction computation.
  - `fprop_inc_percpu()` wraps add with IRQ save/restore.
- Dependencies: percpu counters, spinlocks, seqlocks, GFP flags.
- Integration role: shared rate-limiting/fair-share primitive for subsystems that need decaying proportions without global hot locks.
- Risks: lock/IRQ discipline matters; local state tracks periods separately, so missed transitions or calling conventions around `__fprop_add_percpu*` are easy to get wrong.
- Study notes: this header exposes algorithm shape but not policy; understanding `periods` aging semantics requires the implementation.

## `sources/bpf-next/include/linux/folio_batch.h`
- Purpose: small fixed-capacity container for batching folio operations.
- Important symbols:
  - `FOLIO_BATCH_SIZE` is 31, chosen to keep struct size power-of-two aligned.
  - `struct folio_batch` stores count/index state plus `percpu_pvec_drained`.
  - Inline helpers: init/reinit, count/space, add, and queue-style `folio_batch_next()`.
  - External helpers: `__folio_batch_release()` and `folio_batch_remove_exceptionals()`.
- Dependencies: only `struct folio` forward declaration and basic types.
- Integration role: amortizes page-cache/VM operations by moving groups of folios around instead of singletons.
- Risks: `folio_batch_add()` does not bounds-check; callers must guard with `folio_batch_space()`. Reinit does not clear pointers.
- Study notes: “exceptional entries” are intentionally allowed, so not every entry is guaranteed to be a normal folio pointer until filtered.

## `sources/bpf-next/include/linux/folio_queue.h`
- Purpose: segmented queue abstraction built on `folio_batch`, adding per-slot order metadata and two independent mark bitmaps.
- Important symbols:
  - `struct folio_queue` with embedded `folio_batch vec`, `orders[]`, `next/prev`, `marks`, `marks2`, tracing IDs.
  - Helpers for init, capacity/count/full, mark/set/clear for two mark classes, append/append_mark, fetch folio/order/size, and clear.
  - Compile-time guard that `FOLIO_BATCH_SIZE <= BITS_PER_LONG`.
- Dependencies: `folio_batch.h`, `mm.h`, bit operations, `folio_order()`, `PAGE_SIZE`.
- Integration role: richer queue segment for netfs/readahead-style pipelines where folios move through stages and need per-entry state.
- Risks: append helpers blindly increment `vec.nr`; capacity enforcement is external. Comments mention “third marks” in `folioq_append_mark()` but the struct only has two mark bitmaps, suggesting comment drift.
- Study notes: explicit `next/prev` instead of `list_head` is a deliberate lockless-tail/head design choice.

## `sources/bpf-next/include/linux/font.h`
- Purpose: kernel console font geometry/data API, including raw font storage helpers, rotation, lookup, and built-in font descriptors.
- Important symbols:
  - Geometry helpers `font_glyph_pitch()` and `font_glyph_size()`.
  - Opaque-ish `font_data_t` convention with hidden metadata header before the data buffer.
  - Access/lifetime APIs: `font_data_import/get/put/size/is_equal/export`.
  - Rotation helpers for glyphs and full font data.
  - `struct font_desc` and exported built-in font instances.
- Dependencies: math rounding helper, console font type, basic types.
- Integration role: shared infrastructure for console/font loading and transformations.
- Risks: `font_data_t` looks like raw bytes but carries hidden metadata; bypassing helpers would corrupt refcounts/size/checksum handling. Rotation/export callers must supply compatible geometry.
- Study notes: the hidden header layout is documented here, which is important for any low-level debugging of font memory.

## `sources/bpf-next/include/linux/fortify-string.h`
- Purpose: fortified wrapper layer over common string/memory APIs, adding compile-time diagnostics and runtime bounds checks.
- Important symbols/config:
  - Core macros/types: `__FORTIFY_INLINE`, `FORTIFY_REASON*`, `enum fortify_func`, panic/warn hooks.
  - Underlying function selection differs for KASAN/KMSAN/non-sanitized builds.
  - Overloaded wrappers for `strncpy`, `strnlen`, `strlen`, `sized_strscpy`, `strlcat`, `strcat`, `strncat`, `memset`, `memcpy`, `memmove`, `memscan`, `memcmp`, `memchr`, `memchr_inv`, `kmemdup_noprof`, `strcpy`.
  - `unsafe_memcpy()` is an escape hatch without checking.
  - Uses object-size intrinsics (`__member_size`, `__struct_size`, pass-object-size attrs) heavily.
- Dependencies: compiler support, bug/const/limits headers, sanitizer config, allocation hooks.
- Integration role: foundational hardening header that transparently replaces libc-like primitives throughout the kernel.
- Risks: behavior depends strongly on compiler builtin accuracy and sanitizers; field-vs-struct object size mismatches can warn or panic. `unsafe_memcpy()` is intentionally unguarded and relies entirely on caller discipline.
- Study notes: this file is both API and policy. The comment matrix around `memcpy()` is the clearest summary of current mitigation coverage and gaps.

## `sources/bpf-next/include/linux/fpga/altera-pr-ip-core.h`
- Purpose: tiny registration header for the Altera partial reconfiguration IP core driver.
- Important symbols: single API `alt_pr_register(struct device *dev, void __iomem *reg_base)`.
- Dependencies: MMIO access header `linux/io.h`.
- Integration role: lets a platform-specific driver expose an Altera PR IP block to the generic FPGA framework.
- Risks: no opaque context type here; registration depends on caller passing the right MMIO base and device lifetime.
- Study notes: behavior is entirely implementation-defined elsewhere; this header is just the entry point.

## `sources/bpf-next/include/linux/fpga/fpga-bridge.h`
- Purpose: public API for FPGA bridge devices that gate traffic during reconfiguration.
- Important symbols:
  - `struct fpga_bridge_ops` with enable/query/remove hooks and sysfs attribute groups.
  - `struct fpga_bridge_info` and runtime `struct fpga_bridge`.
  - Lookup/reference APIs: `of_fpga_bridge_get`, `fpga_bridge_get/put`, enable/disable, list helpers.
  - Registration helpers/macros using `THIS_MODULE`.
- Dependencies: device model and `fpga-mgr.h` for `struct fpga_image_info`.
- Integration role: bridge objects sit between regions and managers to quiesce interconnect paths during programming.
- Risks: exclusivity is mutex-based; users must balance `get/put` and list-based acquisition. Bridge remove hook can affect device state during teardown.
- Study notes: the framework is intentionally parallel to manager/region headers, with `*_info` registration patterns repeated across all three.

## `sources/bpf-next/include/linux/fpga/fpga-mgr.h`
- Purpose: core FPGA manager framework header for programming devices with bitstreams or scatter-gather images.
- Important symbols/config:
  - State machine `enum fpga_mgr_states`.
  - Image flags `FPGA_MGR_*`.
  - `struct fpga_image_info` describing firmware source, buffer/SGT layout, timeouts, region ID, overlay.
  - Compatibility ID struct and `struct fpga_manager_info`.
  - `struct fpga_manager_ops` lifecycle: parse header, write init, write/write_sg, complete, status/state, remove.
  - Registration, lookup, lock, and load APIs, including devm forms.
- Dependencies: mutexes, platform devices, scatter-gather types, optional OF overlay pointer.
- Integration role: central programming abstraction consumed by FPGA regions and low-level manager drivers.
- Risks: header/data sizing contracts are subtle (`initial_header_size`, `skip_header`, `header_size`, `data_size`); managers must maintain framework state transitions correctly or userspace-visible state becomes misleading.
- Study notes: compare this with bridge and region headers to see the three-layer FPGA framework model: manager programs, bridge isolates, region orchestrates.

## `sources/bpf-next/include/linux/fpga/fpga-region.h`
- Purpose: orchestration layer representing an FPGA region tied to a manager and optional bridge set.
- Important symbols:
  - `struct fpga_region_info` with manager, compatibility ID, private data, and `get_bridges` callback.
  - Runtime `struct fpga_region` storing bridge list, current image info, compat ID, owner module, callback.
  - APIs: class search, `fpga_region_program_fpga()`, register/unregister helpers.
- Dependencies: device model, manager and bridge framework headers.
- Integration role: region objects collect the resources needed to safely program one reconfigurable portion of an FPGA.
- Risks: `get_bridges` is optional but central to safe reconfiguration; wrong bridge discovery can allow live traffic during programming. Compatibility ID coordination with manager is left to higher layers.
- Study notes: this is a control-plane object; actual data transfer remains in the manager.

## `sources/bpf-next/include/linux/fprobe.h`
- Purpose: lightweight function probe API built on ftrace, with entry/exit callbacks and optional kprobe sharing.
- Important symbols:
  - Callback typedefs `fprobe_entry_cb`, `fprobe_exit_cb`.
  - Address/hash metadata structs `fprobe_hlist_node` and `fprobe_hlist`.
  - Main `struct fprobe` with miss counter, flags, entry data size, handlers, and address lists.
  - Flags `FPROBE_FL_DISABLED` and `FPROBE_FL_KPROBE_SHARED`.
  - Registration APIs by filter/IP/symbol plus unregister/count helpers under `CONFIG_FPROBE`.
  - Soft toggle helpers `disable_fprobe()`/`enable_fprobe()`.
- Dependencies: ftrace, RCU, refcount/rhashtable/slab infrastructure.
- Integration role: convenience layer over ftrace for dynamic instrumentation with optional per-entry private data.
- Risks: disabled config yields `-EOPNOTSUPP` stubs. `entry_data_size` is limited to `MAX_FPROBE_DATA_SIZE`; callers must respect that contract. “Soft-disabled” still leaves hooks installed.
- Study notes: the dual hash structures suggest separate fast-path lookup and existence tracking; implementation details matter for performance.

## `sources/bpf-next/include/linux/fpu.h`
- Purpose: small guard header for floating-point kernel code.
- Important symbols: compile-time check on `_LINUX_FPU_COMPILATION_UNIT`, then inclusion of arch-specific `<asm/fpu.h>`.
- Dependencies: architecture FPU support header.
- Integration role: enforces the kernel rule that FP-using code must live in dedicated compilation units with proper save/restore handling.
- Risks: misuse is caught at compile time, not runtime; this header itself offers no API beyond the arch layer.
- Study notes: the linked documentation path in the error is the key breadcrumb for usage rules.

## `sources/bpf-next/include/linux/framer/framer-provider.h`
- Purpose: provider-side API for the generic framer subsystem.
- Important symbols:
  - `FRAMER_FLAG_POLL_STATUS`.
  - `struct framer_ops` with init/power/status/config hooks plus `flags` and `owner`.
  - `struct framer_provider` for OF translation/registration.
  - Driver-data helpers `framer_set_drvdata()` / `framer_get_drvdata()`.
  - Creation/destruction and provider registration APIs under `CONFIG_GENERIC_FRAMER`; otherwise `-ENOSYS`/no-op stubs.
- Dependencies: exports, core framer header, device tree phandle args.
- Integration role: used by hardware framer drivers to instantiate a `struct framer` and optionally publish OF lookup for consumers.
- Risks: polling flag shifts responsibility to the core to poll `get_status()`, but only if the provider advertises it correctly. Disabled-config stubs can silently turn a provider into an `ERR_PTR(-ENOSYS)` path.
- Study notes: this complements `framer.h`, which is the consumer/runtime side.

## `sources/bpf-next/include/linux/framer/framer.h`
- Purpose: generic framer consumer/runtime API for telecom line interfaces like E1/T1.
- Important symbols:
  - Enums `framer_iface`, `framer_clock_type`, `framer_event`.
  - Data structs `framer_config`, `framer_status`.
  - Runtime `struct framer` with device, ops, mutex, refcount-like init/power counters, regulator, notifier and polling work.
  - Consumer APIs for runtime PM, init/power lifecycle, config/status access, notifier registration, and device lookup/devm lookup under `CONFIG_GENERIC_FRAMER`; stubs otherwise.
- Dependencies: err/mutex/notifier/OF/device/workqueue infrastructure.
- Integration role: shared abstraction for framer consumers, hiding provider-specific control details behind uniform config/status/notification methods.
- Risks: lifecycle is reference-counted by counts in the struct, so mismatched init/power calls can leak state. Disabled-config “optional get” returns `NULL` while normal get returns `ERR_PTR`, so caller conventions matter.
- Study notes: notifier and polling fields show the subsystem supports both interrupt-driven and polled link-state change delivery.

## `sources/bpf-next/include/linux/framer/pef2256.h`
- Purpose: narrow consumer API for the PEF2256 framer chip.
- Important symbols: opaque `struct pef2256`, `pef2256_get_regmap()`, hardware version enum `pef2256_version`, and `pef2256_get_version()`.
- Dependencies: `struct regmap` forward declaration, basic types.
- Integration role: lets related drivers access chip regmap/version without exposing internals.
- Risks: minimal typing means callers must already hold a valid `struct pef2256 *`; no config gating or error semantics are documented here.
- Study notes: likely used by codec/line-interface companion drivers that need direct register access.

## `sources/bpf-next/include/linux/freezer.h`
- Purpose: process/kernel-thread freezer API for suspend/hibernate and cgroup1 freezer interactions.
- Important symbols/config:
  - Global state: `freezer_active` static key, `pm_freezing`, `pm_nosig_freezing`, `freeze_timeout_msecs`.
  - Query helpers `frozen()`, `freezing()`, `cgroup1_freezing()`.
  - Core operations: `freeze_processes`, `freeze_kernel_threads`, thaw variants, `freeze_task`, `set_freezable`.
  - `try_to_freeze()` is the common cooperative check, calling `__refrigerator(false)` after lock debugging.
  - Full API is behind `CONFIG_FREEZER`; otherwise mostly `false`, no-ops, or `-ENOSYS`.
- Dependencies: scheduler, wait queues, atomics, jump labels, debug locks.
- Integration role: common power-management coordination mechanism that tasks opt into cooperatively.
- Risks: the distinction between PM freezer/cgroup1 freezer and cgroup2 freezer is explicit; assuming all freezer mechanisms share this path would be wrong. `try_to_freeze()` may sleep.
- Study notes: the static key is the hot-path optimization; most tasks can cheaply skip freezer logic when inactive.

## `sources/bpf-next/include/linux/fs.h`
- Purpose: core VFS header defining major filesystem objects, flags, locking helpers, inode/file/address-space APIs, VFS entry points, and large amounts of common inline behavior.
- Important symbols/config:
  - Access/mode/attribute flags: `MAY_*`, `FMODE_*`, `ATTR_*`, many inode/file flags.
  - Central structs: `iattr`, `kiocb`, `address_space_operations`, `address_space`, `inode`, `file_ra_state`, `file`, `file_operations`, `inode_operations`, `file_system_type`, `renamedata`, `offset_ctx`.
  - Locking/state helpers for `i_rwsem`, `invalidate_lock`, `i_mmap_rwsem`, inode state bit management, `i_size_read/write`, direct-I/O counters, writable-mapping accounting.
  - VFS API surface: create/link/unlink/rename, open helpers, `vfs_read/write`, mmap dispatch, fsync/remap/copy-range, truncate/fallocate, permission/setattr/getattr, directory iteration helpers, inode lifecycle/lookup, generic file helpers, superblock registration/shutdown.
  - Config-sensitive behavior appears throughout: ACLs, OF, DAX, compat, unicode, freezer-like write protection, idmapped mount support, multigrain timestamps, block I/O.
- Dependencies: effectively the entire VFS/MM/credentials/mounting ecosystem plus arch byteorder.
- Integration role: this is the main contract between filesystem implementations, generic VFS code, and many drivers exposing file semantics.
- Risks: this header encodes many subtle invariants:
  - lock ordering around inode/address-space state;
  - idmapped mount translations via `vfsuid`/`vfsgid`;
  - `file_operations` mmap hooks are mutually exclusive (`mmap` vs `mmap_prepare`);
  - writable/executable exclusion via `i_writecount`;
  - timestamp, dirty-state, and lazytime/multigrain interactions;
  - many helpers assume specific calling context (RCU, write freeze held, inode hashed, etc.).
- Study notes: treat it as a reference map, not a linear read. For study, segment it into: object definitions, flag spaces, locking helpers, lifecycle/reference helpers, VFS syscall-facing helpers, and generic filesystem utilities.
