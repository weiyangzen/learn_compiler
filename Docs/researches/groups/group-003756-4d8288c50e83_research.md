## `sources/bpf-next/include/linux/f75375s.h`
- Purpose: tiny platform-data header for the `f75375s` sensor driver, exposing boot-time PWM defaults when firmware/BIOS does not initialize fans.
- Important symbols: `struct f75375s_platform_data` with `u8 pwm[2]` and `u8 pwm_enable[2]`; the interface is fixed-width and assumes exactly two controllable fan/PWM channels.
- Dependencies/integration: depends on kernel integer typedefs being available transitively; intended for board files / platform registration code that passes per-device configuration into the hardware-monitor driver.
- Risks/study notes: ABI is simple but rigid; any hardware variant with more than two channels needs a different interface. Because it is platform data, it is legacy-style integration rather than self-describing firmware data.

## `sources/bpf-next/include/linux/falloc.h`
- Purpose: internal fallocate/space-reservation definitions layered on top of UAPI constants.
- Important symbols: `struct space_resv` mirrors legacy XFS-style reservation ioctls; `FS_IOC_RESVSP*`, `FS_IOC_UNRESVSP*`, `FS_IOC_ZERO_RANGE`; `FALLOC_FL_MODE_MASK` constrains mutually exclusive operation bits.
- Dependencies/integration: includes `<uapi/linux/falloc.h>` for exported fallocate flags; 32-bit compat support on `CONFIG_X86_64` adds `struct space_resv_32` with packed 64-bit fields to preserve ia32 layout.
- Risks/study notes: ioctl layout is ABI-sensitive; the packed compat struct is the key detail to study for cross-arch syscall/ioctl handling. `FALLOC_FL_MODE_MASK` only covers mode bits, not extra flags like `KEEP_SIZE`.

## `sources/bpf-next/include/linux/fanotify.h`
- Purpose: internal fanotify policy/mask definitions used by fsnotify/fanotify core beyond the raw UAPI.
- Important symbols: grouped masks such as `FANOTIFY_ADMIN_INIT_FLAGS`, `FANOTIFY_USER_INIT_FLAGS`, `FANOTIFY_MARK_FLAGS`, event classes like `FANOTIFY_PERM_EVENTS`, `FANOTIFY_EVENTS`, `FANOTIFY_OUTGOING_EVENTS`, and response validation mask `FANOTIFY_RESPONSE_VALID_MASK`.
- Dependencies/integration: builds on `<uapi/linux/fanotify.h>` and kernel `sysctl.h`; encodes privilege model, mark semantics, and internal-only group flags (`FANOTIFY_UNPRIV`).
- Risks/study notes: this header is central to userspace capability gating and event validity. The `#undef` block intentionally forbids old UAPI “ALL” constants internally to avoid version-skew mistakes.

## `sources/bpf-next/include/linux/fault-inject-usercopy.h`
- Purpose: narrow wrapper for fault-injection of usercopy paths.
- Important symbols: `should_fail_usercopy()` is either externally provided under `CONFIG_FAULT_INJECTION_USERCOPY` or compiled to an inline `false`.
- Dependencies/integration: lightweight include on `<linux/types.h>`; meant to be called by copy_to/from_user-related code without forcing broader fault-injection machinery everywhere.
- Risks/study notes: compile-time stubbing means callers can remain unconditional. Behavior is entirely config-gated, so testing needs the specific Kconfig enabled.

## `sources/bpf-next/include/linux/fault-inject.h`
- Purpose: generic kernel fault-injection control surface for allocators and subsystems.
- Important symbols: `struct fault_attr` captures probability/interval/count/ranges/filtering, `DECLARE_FAULT_ATTR`, `setup_fault_attr()`, `should_fail_ex()`, `should_fail()`, plus configfs/debugfs helpers and subsystem hooks like `should_fail_alloc_page()` and `should_failslab()`.
- Dependencies/integration: under `CONFIG_FAULT_INJECTION` it pulls in atomics, configfs, ratelimiting, debugfs/configfs support. Under disabled configs it provides no-op types and inline stubs.
- Risks/study notes: this is heavily Kconfig-polymorphic; object layout only exists when the feature is on. Study the initializer carefully: defaults like `times=1`, `interval=1`, `require_end=ULONG_MAX`, and disabled ratelimit are part of expected semantics.

## `sources/bpf-next/include/linux/fb.h`
- Purpose: primary internal fbdev API header, defining framebuffer state, ops, helpers, deferred I/O, tileblitting, mode handling, EDID/modelist helpers, and registration interfaces.
- Important symbols: `struct fb_info` is the core device object; `struct fb_ops` is the driver callback vtable; helper ops macros such as `FB_DEFAULT_IOMEM_OPS`, deferred-I/O generator macros, accel/state flags (`FBINFO_*`), and mode/color-map structures (`fb_monspecs`, `fb_videomode`, `fb_pixmap`).
- Dependencies/integration: sits between UAPI `<uapi/linux/fb.h>`, fbcon, console, backlight/LCD, deferred I/O, mode database, and architecture video headers. Many declarations are only meaningful when companion configs are enabled.
- Risks/study notes: this header mixes ABI-facing structures, driver contracts, and convenience macros, so it is a high-coupling interface. There is a visible macro bug: `fb_notice(info, ...)` formats `(fb_info)->node` instead of `(info)->node`, unlike neighboring macros. Deferred-I/O generator macros are also important because they silently wrap drawing/write paths with damage tracking.

## `sources/bpf-next/include/linux/fbcon.h`
- Purpose: fb console integration shim between generic fbdev and the framebuffer console implementation.
- Important symbols: lifecycle hooks like `fb_console_init/exit`, registration hooks `fbcon_fb_registered/unregistered`, mode/modelist update functions, blanking/remap/ioctl helpers.
- Dependencies/integration: depends on `CONFIG_FRAMEBUFFER_CONSOLE`; with the config off, all functions become trivial inline stubs so fbdev code can call them unconditionally.
- Risks/study notes: interface is intentionally thin and compile-time abstracted. When reviewing fb drivers, these hooks indicate where console coordination occurs.

## `sources/bpf-next/include/linux/fcdevice.h`
- Purpose: kernel-side helper declaration for Fibre Channel network devices.
- Important symbols: `alloc_fcdev(int sizeof_priv)` under `__KERNEL__`.
- Dependencies/integration: imports `<linux/if_fc.h>` for link-layer definitions; intended for network drivers allocating `struct net_device` with FC semantics and private storage.
- Risks/study notes: minimal legacy header; there is no userspace-facing content here beyond transitive link-layer constants.

## `sources/bpf-next/include/linux/fcntl.h`
- Purpose: internal VFS/open/fcntl flag validation and lock-command classification layer on top of UAPI `fcntl`.
- Important symbols: `VALID_OPEN_FLAGS`, `VALID_RESOLVE_FLAGS`, `OPEN_HOW_SIZE_VER0/LATEST`, `force_o_largefile()`, and `IS_GETLK*` / `IS_SETLK*` / `IS_SETLKW*` families.
- Dependencies/integration: extends `<uapi/linux/fcntl.h>` with kernel build-time config knowledge like `CONFIG_ARCH_32BIT_OFF_T` and `BITS_PER_LONG`.
- Risks/study notes: lock-command classification is architecture-dependent; on 64-bit, native `F_GETLK/F_SETLK/F_SETLKW` are treated as the 64-bit form. `OPEN_HOW_SIZE_LATEST` is versioning glue for extensible syscalls like `openat2()`.

## `sources/bpf-next/include/linux/fd.h`
- Purpose: compat definitions for floppy-disk ioctl data structures.
- Important symbols: `struct compat_floppy_struct` and `FDGETPRM32`.
- Dependencies/integration: only active under `CONFIG_COMPAT`, using `<linux/compat.h>` types to preserve 32-bit userspace ioctl layout on 64-bit kernels.
- Risks/study notes: purely ABI glue; pointer field `name` becomes `compat_caddr_t`, so any ioctl marshaling must preserve exact field order and width.

## `sources/bpf-next/include/linux/fddidevice.h`
- Purpose: kernel-side helper declarations for FDDI network devices.
- Important symbols: `fddi_type_trans()` and `alloc_fddidev()`.
- Dependencies/integration: imports `<linux/if_fddi.h>` and is only relevant in kernel builds. Used by network drivers to classify packets and allocate FDDI `net_device` instances.
- Risks/study notes: small legacy networking interface; behavior depends on implementations elsewhere.

## `sources/bpf-next/include/linux/fdtable.h`
- Purpose: core file-descriptor table internals behind `struct files_struct`.
- Important symbols: `struct fdtable`, `struct files_struct`, `files_fdtable()`, `files_lookup_fd_raw()`, `files_lookup_fd_locked()`, `close_on_exec()`, and exported lifecycle/dup/iterate functions.
- Dependencies/integration: ties together RCU, spinlocks, speculative-execution hardening (`array_index_mask_nospec`), VFS `struct file`, and process fd-table sharing/duplication.
- Risks/study notes: concurrency rules are central. `files_lookup_fd_raw()` deliberately masks out-of-bounds speculative access and may read slot 0 then mask the result. `files_struct` is cacheline-partitioned into read-mostly and write-heavy regions.

## `sources/bpf-next/include/linux/fec.h`
- Purpose: platform data for Freescale/NXP FEC Ethernet controller instances.
- Important symbols: `struct fec_platform_data` with `phy_interface_t phy`, fixed `mac[ETH_ALEN]`, and `sleep_mode_enable()` callback.
- Dependencies/integration: consumed by platform/SoC board code and FEC driver code; depends on `<linux/phy.h>` for PHY interface enumeration.
- Risks/study notes: legacy platform-data path again; MAC and PHY mode are static boot-time configuration, not dynamic discovery.

## `sources/bpf-next/include/linux/fiemap.h`
- Purpose: kernel-side fiemap request context and helper prototypes for filesystem extent mapping.
- Important symbols: `struct fiemap_extent_info`, `fiemap_prep()`, `fiemap_fill_next_extent()`.
- Dependencies/integration: builds on UAPI `<uapi/linux/fiemap.h>` and VFS inode types from `<linux/fs.h>`; used by filesystems implementing `FIEMAP`.
- Risks/study notes: `fi_extents_start` is a userspace pointer, so implementations must use the helpers instead of open-coding copies. `fiemap_prep()` is the flag-validation/generic-prep entry point to look up in implementations.

## `sources/bpf-next/include/linux/file.h`
- Purpose: high-level file reference/fd acquisition helpers and cleanup-class abstractions for VFS code.
- Important symbols: `struct fd` packed with low-bit flags, `fdget()/fdput()` family, `fget()` family, `FD_PREPARE`, `fd_publish()`, `FD_ADD()`, and cleanup classes via `DEFINE_CLASS`/`DEFINE_FREE`.
- Dependencies/integration: bridges fd table allocation, `struct file` refcounting, and scope-based cleanup infrastructure from `<linux/cleanup.h>`.
- Risks/study notes: low-bit tagging in `struct fd.word` assumes pointer alignment. The newer `fd_prepare`/`FD_ADD` path is designed to unify fd allocation and file ownership transfer; understanding `take_fd()` and destructor behavior is important to avoid double-release bugs.

## `sources/bpf-next/include/linux/file_ref.h`
- Purpose: specialized file reference-count implementation designed for file objects, including SLAB_TYPESAFE_BY_RCU reuse behavior.
- Important symbols: sentinel ranges `FILE_REF_*`, `file_ref_t`, `file_ref_init()`, `file_ref_get()`, `file_ref_inc()`, `file_ref_put()`, `file_ref_put_close()`, `file_ref_read()`.
- Dependencies/integration: uses `atomic_long` semantics and explicit preemption control; intended to replace generic refcount patterns for `struct file`.
- Risks/study notes: the counter stores `count - 1`, so zero raw value means one live ref. Dead/saturation zones are deliberate to tolerate races and recycled objects. `file_ref_put()` disables preemption around the decrement path to avoid slab-page UAF during RCU-safe reuse.

## `sources/bpf-next/include/linux/fileattr.h`
- Purpose: VFS-normalized interface for miscellaneous inode flags and XFS-style extended attributes.
- Important symbols: flag masks (`FS_COMMON_FL`, `FS_XFLAGS_MASK`, etc.), `struct file_kattr`, `fileattr_has_fsx()`, VFS/ioctl helpers like `vfs_fileattr_get/set()` and `ioctl_fsgetxattr/fssetxattr`.
- Dependencies/integration: meant to reconcile ext-family `FS_IOC_{GET,SET}FLAGS` and XFS `fsxattr` semantics in one internal representation.
- Risks/study notes: `flags_valid` and `fsx_valid` are selectors, so callers must not treat all fields as populated. `fileattr_has_fsx()` shows exactly which extended fields exceed plain `flags` expressiveness.

## `sources/bpf-next/include/linux/filelock.h`
- Purpose: central kernel file locking / lease / delegation API and data structures.
- Important symbols: lock type flags `FL_*`, `struct file_lock_core`, `struct file_lock`, `struct file_lease`, manager callback tables, VFS entry points (`vfs_lock_file`, `posix_lock_file`, `break_lease`, `break_deleg`, etc.), and extensive no-op fallbacks under `!CONFIG_FILE_LOCKING`.
- Dependencies/integration: tightly coupled to VFS `struct file/inode`, NFS lock state (`<linux/nfs_fs_i.h>`), wait queues, list management, and fcntl lease/delegation paths.
- Risks/study notes: this interface is concurrency-heavy and configuration-heavy. Memory-order comments around `locks_inode_context()`/lease breaking matter. The split between `file_lock_core` and `file_lock` is important for list/blocker infrastructure. When `CONFIG_FILE_LOCKING` is off, semantics degrade to stubs that often return `-ENOLCK` or `-EINVAL`.

## `sources/bpf-next/include/linux/filter.h`
- Purpose: the main in-kernel BPF execution/JIT/filter support header, spanning instruction builders, program execution helpers, BPF runtime/JIT APIs, skb/XDP helpers, and classic filter compatibility.
- Important symbols: huge macro set for encoding eBPF instructions (`BPF_MOV*`, `BPF_LDX_MEM`, `BPF_CALL_*`, etc.), helper-definition macros `BPF_CALL_x`, runtime structs like `sock_fprog_kern`, `bpf_binary_header`, `sk_filter`, redirect context structs, and execution helpers like `bpf_prog_run()`, `bpf_prog_run_save_cb()`, `__bpf_xdp_redirect_map()`.
- Dependencies/integration: touches networking, verifier/JIT, scheduler timing, kallsyms, memory permissions, XDP, classic socket filters, per-task BPF network context, and many config gates (`CONFIG_BPF_JIT`, `CONFIG_NET`, `CONFIG_BPF_SYSCALL`, `CONFIG_INET`).
- Risks/study notes: this header encodes both ISA-construction rules and runtime invariants, so it is ABI- and arch-sensitive. Many helpers assume migration/preemption state. The per-task `bpf_net_context` lazy-init flags are subtle. JIT memory-permission helpers (`set_memory_ro[x]`) are security-sensitive and config-dependent.

## `sources/bpf-next/include/linux/find.h`
- Purpose: generic bitmap bit-search API with inline small-constant fast paths and iterator macros.
- Important symbols: `find_next_bit`, `find_next_zero_bit`, `find_first_bit`, `find_nth_bit`, combined searches (`and`, `andnot`, `or`), endian-specific `_le` variants, wraparound helpers, and iteration macros like `for_each_set_bit`, `for_each_set_bitrange`, `for_each_set_clump8`.
- Dependencies/integration: only meant to be included via `<linux/bitmap.h>`; relies on bitops helpers, `small_const_nbits()`, `GENMASK`, `__ffs`, `ffz`, `fns`, and byteorder handling.
- Risks/study notes: the inline small-bitmap path is important for codegen and constant folding. Big-endian `_le` helpers explicitly `swab()` words, which is easy to overlook when debugging cross-endian bitmap semantics.

## `sources/bpf-next/include/linux/fips.h`
- Purpose: tiny FIPS-mode status and failure-notification interface.
- Important symbols: `fips_enabled`, `fips_fail_notif_chain`, `fips_fail_notify()`.
- Dependencies/integration: only real under `CONFIG_CRYPTO_FIPS`; otherwise `fips_enabled` is a macro constant `0` and notification is a no-op.
- Risks/study notes: consumers must tolerate compile-time stubbing. The notifier chain implies multiple crypto/security subsystems can react to FIPS failure events.

## `sources/bpf-next/include/linux/firewire.h`
- Purpose: primary internal FireWire/IEEE-1394 core API, covering CSR parsing, card/device/unit objects, async transactions, address handlers, descriptors, isochronous streaming, and bus-management support.
- Important symbols: CSR offsets/keys, `struct fw_card`, `struct fw_device`, `struct fw_unit`, `struct fw_packet`, `struct fw_transaction`, `struct fw_address_handler`, `struct fw_iso_context`, plus helpers like `fw_send_request()`, `fw_core_add_address_handler()`, `fw_iso_context_*()`.
- Dependencies/integration: deep coupling with device model, DMA, workqueues, timers, kref, sysfs, bus reset handling, and controller-driver callbacks. This is the public internal contract between `firewire-core` and FireWire drivers.
- Risks/study notes: several comments encode hard ordering guarantees, especially generation vs. node ID visibility across bus resets. Callback context varies: some transaction callbacks can run immediately in caller context for local-node or prequeue errors. Isochronous paths mix DMA buffers and workqueue-driven completion processing.

## `sources/bpf-next/include/linux/firmware-map.h`
- Purpose: optional firmware memory-map registration API.
- Important symbols: `firmware_map_add_early()`, `firmware_map_add_hotplug()`, `firmware_map_remove()`.
- Dependencies/integration: feature exists only with `CONFIG_FIRMWARE_MEMMAP`; otherwise all calls return success stubs.
- Risks/study notes: callers can use it unconditionally, but behavior silently disappears without the config. The API is range- and type-string-based, so consistency of `type` labels matters elsewhere, not here.

## `sources/bpf-next/include/linux/firmware.h`
- Purpose: generic kernel firmware-loader API, including classic firmware fetch and newer firmware upload support.
- Important symbols: `struct firmware`, request/release functions (`request_firmware*`, `release_firmware`), `firmware_request_builtin()`, upload-side `enum fw_upload_err`, `struct fw_upload`, `struct fw_upload_ops`, `firmware_upload_register()`, and cleanup macro `DEFINE_FREE(firmware, ...)`.
- Dependencies/integration: front-door API for drivers using built-in firmware blobs, userspace firmware loader, platform fallback, direct/buffered requests, async callbacks, and sysfs-backed upload flows; heavily config-gated by `CONFIG_FW_LOADER` / `CONFIG_FW_UPLOAD`.
- Risks/study notes: disabled-config stubs generally return `-EINVAL`, not `-EOPNOTSUPP`. Upload callbacks have strict semantics: `prepare`, repeated `write`, `poll_complete`, async `cancel`, optional `cleanup`. The `struct firmware` has private loader fields drivers must not touch.

## `sources/bpf-next/include/linux/firmware/broadcom/tee_bnxt_fw.h`
- Purpose: Broadcom BNXT TEE firmware service hooks.
- Important symbols: `tee_bnxt_fw_load()` and `tee_bnxt_copy_coredump()`.
- Dependencies/integration: minimal interface likely consumed by BNXT firmware/diagnostic code to load firmware via trusted execution and extract coredump data.
- Risks/study notes: no config stubs or structure definitions here, so callers require the implementation to be linked. Buffer/offset semantics for coredump copy are ABI-significant but not defined in this header.

## `sources/bpf-next/include/linux/firmware/cirrus/cs_dsp.h`
- Purpose: comprehensive Cirrus Logic DSP firmware/control API for ADSP1/ADSP2/Halo cores.
- Important symbols: region masks/constants, `struct cs_dsp`, `cs_dsp_coeff_ctl`, algorithm/region descriptors, client callback table `cs_dsp_client_ops`, lifecycle APIs (`*_init`, `*_power_up/down`, `run`, `stop`, `remove`), control read/write helpers, write-sequence helpers, and bitstream chunk utilities (`struct cs_dsp_chunk`).
- Dependencies/integration: built on regmap, firmware loader, debugfs, mutexes, and WMFW firmware metadata. It is the main contract between Cirrus codec/amp drivers and shared DSP support code.
- Risks/study notes: `pwr_lock` serializes most power/control transitions. The API is stateful (`booted`, `running`, `hibernating`) and firmware-format-aware (`fw_id`, `fw_vendor_id`, `wmfw_ver`). DSP word size is 24 bits (`CS_DSP_DATA_WORD_SIZE == 3`), which is an easy source of packing mistakes.

## `sources/bpf-next/include/linux/firmware/cirrus/cs_dsp_test_utils.h`
- Purpose: KUnit-oriented test scaffolding for `cs_dsp` and WMFW/bin firmware generation/mocking.
- Important symbols: `struct cs_dsp_test`, mock algorithm/control descriptors, XM header builder, region metadata externs, mock regmap helpers, mock firmware builders for `.bin` and `.wmfw` payloads, and utilities to synthesize firmware/config memory layouts.
- Dependencies/integration: depends on KUnit, regmap, and the WMFW format header. This is test-only infrastructure for constructing synthetic DSP environments and firmware blobs.
- Risks/study notes: there is no header guard in the provided snippet, so duplicate inclusion protection must come from build context or surrounding includes. It exposes many builders returning `struct firmware *`, indicating tests exercise the same loader path as production code.

## `sources/bpf-next/include/linux/firmware/cirrus/wmfw.h`
- Purpose: on-disk firmware format description for Wolfson/Cirrus DSP firmware and coefficient files.
- Important symbols: packed structs for headers/footers (`wmfw_header`, `wmfw_footer`), core- and algorithm-ID blocks, algorithm metadata (`wmfw_adsp_alg_data`), coefficient descriptors (`wmfw_adsp_coeff_data`, `wmfw_coeff_item`), and constants for core types, memory regions, control flags, and metadata block types.
- Dependencies/integration: shared contract between firmware-producing tools and kernel DSP loaders; used directly by `cs_dsp` parsing code.
- Risks/study notes: all structs are `__packed` and mix little-endian and big-endian fields depending on block type, so parsers must be format-aware at field granularity. Region constants like `WMFW_HALO_*_PACKED` vs `*_LONG` are critical for address interpretation.

## `sources/bpf-next/include/linux/firmware/imx/dsp.h`
- Purpose: NXP i.MX DSP IPC abstraction over mailbox channels.
- Important symbols: `DSP_MU_CHAN_NUM`, `struct imx_dsp_chan`, `struct imx_dsp_ops`, `struct imx_dsp_ipc`, simple private-data accessors, and channel/doorbell functions.
- Dependencies/integration: mailbox framework plus device model; host<->DSP communication is modeled as four MU channels.
- Risks/study notes: feature is config-gated by `CONFIG_IMX_DSP`; disabled builds return `-ENOTSUPP` or `ERR_PTR(-EOPNOTSUPP)`. The ops split request vs reply handling, so callers must map channel indices consistently.

## `sources/bpf-next/include/linux/firmware/imx/ipc.h`
- Purpose: base RPC message definitions and transport entry points for i.MX System Controller Unit IPC.
- Important symbols: `IMX_SC_RPC_VERSION`, `IMX_SC_RPC_MAX_MSG`, `enum imx_sc_rpc_svc`, `struct imx_sc_rpc_msg`, `imx_scu_call_rpc()`, `imx_scu_get_handle()`.
- Dependencies/integration: foundation for higher-level SCU service APIs in `sci.h` and `svc/*`; config-gated by `CONFIG_IMX_SCU`.
- Risks/study notes: message header is only 4 bytes and intended to prefix fixed-size RPC payloads. Disabled-config stubs use `-ENOTSUPP`.

## `sources/bpf-next/include/linux/firmware/imx/s4.h`
- Purpose: minimal RPC header definition for i.MX S4 IPC messages.
- Important symbols: forward declaration `struct imx_s4_ipc` and packed `struct imx_s4_rpc_msg` with `ver/size/cmd/tag`.
- Dependencies/integration: apparently a sibling protocol to SCU RPC, but the snippet only defines the message header.
- Risks/study notes: packed layout is ABI-critical; no helpers or config stubs are provided here.

## `sources/bpf-next/include/linux/firmware/imx/sci.h`
- Purpose: umbrella public SCI header that exposes SCU IPC plus PM/RM/MISC service APIs and IRQ-related helpers.
- Important symbols: SCU notifier/IRQ control functions and `imx_scu_soc_init()`, all config-gated on `CONFIG_IMX_SCU`.
- Dependencies/integration: includes `ipc.h` and service-specific headers `svc/misc.h`, `svc/pm.h`, `svc/rm.h`; this is the common include for i.MX SCU clients.
- Risks/study notes: disabled-config stubs consistently return `-EOPNOTSUPP`, making this header safe for broad inclusion.

## `sources/bpf-next/include/linux/firmware/imx/sm.h`
- Purpose: SCMI-based i.MX misc/CPU/LMM control API.
- Important symbols: SoC-specific control IDs (`SCMI_IMX95_CTRL_*`, `SCMI_IMX94_CTRL_*`, `SCMI_IMX952_CTRL_*`), misc control getters/setters, CPU start/status/reset-vector APIs, `enum scmi_imx_lmm_op`, and LMM operation/info/reset-vector calls.
- Dependencies/integration: layered on top of `linux/scmi_imx_protocol.h`; split by driver configs `CONFIG_IMX_SCMI_MISC_DRV`, `CONFIG_IMX_SCMI_CPU_DRV`, `CONFIG_IMX_SCMI_LMM_DRV`.
- Risks/study notes: this is not SCU IPC; it is SCMI-facing. Control IDs are SoC-specific constants, so misuse across families is a realistic integration risk. There is a visible typo in the comment: “shutdown pperation”.

## `sources/bpf-next/include/linux/firmware/imx/svc/misc.h`
- Purpose: public SCU MISC service API and function IDs.
- Important symbols: `enum imx_misc_func`, `imx_sc_misc_set_control()`, `imx_sc_misc_get_control()`, and `imx_sc_pm_cpu_start()`.
- Dependencies/integration: includes `sci.h`, so it nests within the broader SCU service model; real implementations only exist with `CONFIG_IMX_SCU`.
- Risks/study notes: naming is slightly surprising because `imx_sc_pm_cpu_start()` lives in the MISC service header. Callers need the SCU IPC handle, so this is a thin RPC shim, not a standalone subsystem.

## `sources/bpf-next/include/linux/firmware/imx/svc/pm.h`
- Purpose: SCU power-management service constants and function IDs.
- Important symbols: `enum imx_sc_pm_func`, power mode constants (`IMX_SC_PM_PW_MODE_*`), clock selectors (`IMX_SC_PM_CLK_*`), and parent-clock constants.
- Dependencies/integration: included from SCI clients to construct RPC requests for SCU PM services.
- Risks/study notes: mostly constants; several symbolic aliases overlap numerically (`IMX_SC_PM_CLK_CPU` and `IMX_SC_PM_CLK_PER` both `2`, etc.), so context determines meaning.

## `sources/bpf-next/include/linux/firmware/imx/svc/rm.h`
- Purpose: SCU resource-management service constants and a small public query API.
- Important symbols: `enum imx_sc_rm_func`, `imx_sc_rm_is_resource_owned()`, `imx_sc_rm_get_resource_owner()`.
- Dependencies/integration: part of the SCI service stack; active only under `CONFIG_IMX_SCU`.
- Risks/study notes: disabled-config behavior is asymmetric: `is_resource_owned()` returns `true`, not an error, which avoids blocking consumers in non-SCU builds but can mask absence of the feature.

## `sources/bpf-next/include/linux/firmware/intel/stratix10-smc.h`
- Purpose: detailed SMC protocol definition for Intel/Altera Stratix10 secure firmware services.
- Important symbols: macros to build SIP SMC IDs (`INTEL_SIP_SMC_*_CALL_VAL`), global status codes, and a large catalog of function IDs/macros for FPGA config, register access, RSU, mailbox, FCS crypto/auth, HWMON, and async polling.
- Dependencies/integration: shared ABI between kernel EL1 drivers and out-of-tree/firmware EL3 monitor code; relies on ARM SMCCC conventions.
- Risks/study notes: this is essentially a protocol spec encoded as C macros/comments, so field/register semantics are the core content. Physical-address passing is explicit. Async vs fast/std-call distinction matters for driver design. Typos in comments exist but the numeric interface is what matters.

## `sources/bpf-next/include/linux/firmware/intel/stratix10-svc-client.h`
- Purpose: higher-level client API for the Stratix10 service layer that wraps secure firmware services.
- Important symbols: client names (`SVC_CLIENT_*`), status-bit indices, command enum `stratix10_svc_command_code`, message/response structs, client registration struct, synchronous channel/memory/send/done APIs, and async channel APIs (`add_async_client`, `async_send`, `async_poll`, `async_done`).
- Dependencies/integration: sits above the low-level SMC/mailbox protocol and exposes a device-centric service-channel abstraction to FPGA/RSU/FCS/HWMON drivers.
- Risks/study notes: status values are documented as “bit number”, not masks, so consumers must interpret them carefully. Payload pointers imply shared DMA-capable memory management via service-layer alloc/free helpers.

## `sources/bpf-next/include/linux/firmware/mediatek/mtk-adsp-ipc.h`
- Purpose: MediaTek ADSP mailbox IPC abstraction.
- Important symbols: request/response channel indices/opcodes, `struct mtk_adsp_ipc_ops`, per-channel `struct mtk_adsp_chan`, top-level `struct mtk_adsp_ipc`, private-data accessors, and `mtk_adsp_ipc_send()`.
- Dependencies/integration: mailbox client/controller interfaces and device model; likely used by ADSP remoteproc/audio drivers.
- Risks/study notes: unlike i.MX, there are no config stubs here, so linkage depends on always-available implementation. Operation model is deliberately tiny: send an opcode on a selected mailbox channel and dispatch callbacks elsewhere.

## `sources/bpf-next/include/linux/firmware/meson/meson_sm.h`
- Purpose: Amlogic Meson secure-monitor firmware call interface.
- Important symbols: secure command indices (`SM_EFUSE_READ`, `SM_GET_CHIP_ID`, etc.), `meson_sm_call()`, buffer write/read variants, and `meson_sm_get()`.
- Dependencies/integration: secure firmware interaction is abstracted behind a `struct meson_sm_firmware *` retrieved from a device-tree firmware node.
- Risks/study notes: three call forms suggest scalar-only, write-buffer, and read-buffer protocols. As with other firmware RPC headers, the numeric command indices are ABI-critical and the actual transport/ownership rules live in the implementation.
