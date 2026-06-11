## `sources/bpf-next/include/xen/interface/io/vscsiif.h`
- Purpose: public Xen pvSCSI wire-format header. It documents XenStore negotiation keys and defines the request/response ABI carried over a Xen ring.
- Important symbols: `VSCSIIF_ACT_*` action codes, `VSCSIIF_SG_TABLESIZE` (26 direct SG entries), `VSCSIIF_SG_GRANT` bit in `nr_segments`, fixed-size `struct vscsiif_request` and `struct vscsiif_response`, result-decoding macros like `XEN_VSCSIIF_RSLT_HOST(x)`.
- Dependencies/integration: includes `ring.h` and `grant_table.h`; ends with `DEFINE_RING_TYPES(vscsiif, ...)`, so backend/frontend code depends on these exact struct sizes and field ordering.
- Risks: ABI is size-sensitive and explicitly tied to older Linux values (`VSCSIIF_MAX_COMMAND_SIZE`, sense size). `nr_segments` multiplexes count and indirection flag, so parsing mistakes can corrupt SG handling. XenStore feature `feature-sg-grant` changes interpretation of `seg[]`.
- Study notes: read this as protocol spec first, especially the XenStore examples and the direct-vs-indirect SG rules.

## `sources/bpf-next/include/xen/interface/io/xenbus.h`
- Purpose: minimal public XenBus state machine definition shared by frontend/backend components.
- Important symbols: `enum xenbus_state` with lifecycle states from `Unknown` through `Connected`, `Closing`, `Closed`, plus reconfiguration states `Reconfiguring` and `Reconfigured`.
- Integration role: higher-level XenBus code uses these numeric states for XenStore-visible synchronization and hotplug sequencing.
- Risks: the enum values are protocol-visible; changing numbering would break peer coordination.
- Study notes: this file is intentionally narrow; combine it with Linux `include/xen/xenbus.h` for driver-side APIs.

## `sources/bpf-next/include/xen/interface/io/xs_wire.h`
- Purpose: XenStore daemon/client wire protocol definition for socket/ring messaging.
- Important symbols: `enum xsd_sockmsg_type`, `struct xsd_sockmsg`, `struct xenstore_domain_interface`, ring constants such as `XENSTORE_RING_SIZE`, payload/path limits, and server feature bits like `XENSTORE_SERVER_FEATURE_RECONNECTION`.
- Dependencies/integration: used by XenStore user/kernel clients and shared-memory transport; `xenbus.h` in the Linux tree references `struct xenstore_domain_interface`.
- Risks: payload and path maxima are protocol constraints; violating `XENSTORE_PAYLOAD_MAX` is explicitly called a protocol error. `xsd_errors[]` depends on errno names being in scope where included.
- Study notes: distinguish synchronous replies from async watch events; both travel through the same response ring.

## `sources/bpf-next/include/xen/interface/memory.h`
- Purpose: public Xen memory hypercall ABI for reservation, exchange, physmap mapping, memory-map queries, and resource acquisition.
- Important symbols: `XENMEM_*` op numbers, `struct xen_memory_reservation`, `xen_memory_exchange`, `xen_add_to_physmap{,_range}`, `xen_mem_acquire_resource`, and `XENMAPSPACE_*` selectors.
- Dependencies/integration: relies on Xen scalar/guest-handle types and `DEFINE_GUEST_HANDLE_STRUCT`; callers pass these structs to `__HYPERVISOR_memory_op`.
- Risks: many fields are dual IN/OUT and semantically overloaded by op code; callers must initialize fields exactly as documented (`nr_exchanged` must start at zero). Some ops are arch-conditional in comments, so consumers cannot assume universal availability.
- Study notes: pay attention to GMFN/GPFN/MFN distinctions; this header uses all three and the meaning changes by command.

## `sources/bpf-next/include/xen/interface/nmi.h`
- Purpose: NMI hypercall ABI and x86-oriented NMI reason bit definitions.
- Important symbols: `XEN_NMIREASON_*` bitmasks, `XENNMI_register_callback`, `XENNMI_unregister_callback`, and `struct xennmi_callback`.
- Dependencies/integration: includes `xen.h`; used via `__HYPERVISOR_nmi_op`.
- Risks: comments say registration only meaningfully works for dom0 vcpu0; other callers get `EINVAL`. Reason bits are described as currently x86-specific.
- Study notes: small file, but its values are part of the guest/hypervisor contract.

## `sources/bpf-next/include/xen/interface/physdev.h`
- Purpose: public physical-device hypercall ABI for IRQ, PIRQ, APIC, PCI, MSI/MSI-X, and related dom0 hardware management.
- Important symbols: many `PHYSDEVOP_*` command numbers; structs like `physdev_eoi`, `physdev_map_pirq`, `physdev_manage_pci_ext`, `physdev_pci_device_add`, `pci_device_reset`, `physdev_dbgp_op`; status flags `XENIRQSTAT_*`.
- Dependencies/integration: uses Xen core types such as `domid_t`, `xen_ulong_t`; tied to `__HYPERVISOR_physdev_op`.
- Risks: this is ABI-heavy and contains legacy compatibility aliases plus obsolete operations. Several structs use flexible-array or compiler-specific zero-length array patterns, which matters for user/kernel ABI consumers.
- Study notes: separate old compat wrapper `struct physdev_op` from current per-command structs; they coexist for interface-version compatibility.

## `sources/bpf-next/include/xen/interface/platform.h`
- Purpose: dom0-oriented platform hypercall ABI covering clock setting, memory types, microcode, EFI runtime, firmware info, ACPI sleep, CPU frequency, CPU hotplug, PM info, and symbol lookup.
- Important symbols: `XENPF_INTERFACE_VERSION`, `XENPF_*` command numbers, `struct xen_platform_op` tagged union, EFI subcommand constants `XEN_EFI_*`, and data structs such as `xenpf_firmware_info`, `xenpf_getidletime`, `xenpf_set_processor_pminfo`.
- Dependencies/integration: includes `xen/interface/xen.h`; consumers populate `xen_platform_op.cmd` plus `interface_version`.
- Risks: union-heavy ABI with many architecture- and firmware-specific branches; wrong `cmd`/union pairing will misinterpret memory. Several fields are marked MBZ or have direction-specific semantics.
- Study notes: treat this as a syscall multiplexor spec; the final `pad[128]` shows the union must remain large and stable.

## `sources/bpf-next/include/xen/interface/sched.h`
- Purpose: guest-visible scheduler hypercall ABI for yielding, blocking, shutdown, polling event channels, watchdogs, and pin override.
- Important symbols: `SCHEDOP_*`, structs `sched_shutdown`, `sched_poll`, `sched_remote_shutdown`, `sched_watchdog`, `sched_pin_override`, and shutdown reasons `SHUTDOWN_*`.
- Dependencies/integration: includes event channel types and is used with `__HYPERVISOR_sched_op`/`sched_op_compat`.
- Risks: suspend has extra calling-convention requirements on x86 PV guests (`RDX/EDX` start-info MFN). `SCHEDOP_pin_override` is restricted to hardware domain and cpupool membership.
- Study notes: comments are part of the ABI; they explain semantics that are not inferable from the structs alone.

## `sources/bpf-next/include/xen/interface/vcpu.h`
- Purpose: VCPU management ABI for initialization, bring-up/down, runstate/time sharing, timers, vcpu_info relocation, and NMI delivery.
- Important symbols: `VCPUOP_*`, `struct vcpu_runstate_info`, `RUNSTATE_*`, `vcpu_register_runstate_memory_area`, timer structs, `vcpu_register_vcpu_info`, `vcpu_get_physid`, `vcpu_register_time_memory_area`.
- Dependencies/integration: paired with `__HYPERVISOR_vcpu_op`; shares types with `xen/interface/xen.h` (`vcpu_time_info`, `vcpu_info`).
- Risks: some operations are explicitly asynchronous (`VCPUOP_down`); shared-memory registration semantics differ by architecture and address type. The union fields in registration structs are ABI-sensitive.
- Study notes: this is central for stolen-time/runstate plumbing in Linux Xen support.

## `sources/bpf-next/include/xen/interface/version.h`
- Purpose: Xen version/query hypercall ABI.
- Important symbols: `XENVER_*` selectors, structs for `xen_extraversion`, `xen_compile_info`, `xen_capabilities_info`, `xen_changeset_info`, `xen_platform_parameters`, `xen_feature_info`, `xen_commandline`, `xen_build_id`.
- Dependencies/integration: includes `features.h` via this header, so feature submaps are defined alongside the query struct.
- Risks: `XENVER_version` is unusual because success is returned as major:minor rather than zero. `xen_build_id` uses a flexible buffer and caller-supplied length.
- Study notes: this header is query-only, but still ABI-critical because buffer sizes are fixed.

## `sources/bpf-next/include/xen/interface/xen-mca.h`
- Purpose: x86 Xen machine-check architecture ABI for error fetch/ack, notification, CPU info, MSR injection, and exported MCE log structures.
- Important symbols: `__HYPERVISOR_mca`, `XEN_MCA_INTERFACE_VERSION`, `MC_TYPE_*`, `mcinfo_*` record structs, `mc_info`, helper macros `x86_mcinfo_first/next`, inline `x86_mcinfo_lookup`, `struct xen_mc`, `struct xen_mce`, `struct xen_mce_log`.
- Dependencies/integration: defines both hypercall-facing structs and log/shared-format structs intended for dom0/userspace tooling.
- Risks: record walking depends on embedded `size` fields being valid; malformed data can break iteration. Comments note struct layout stability requirements for userspace `mcelog`.
- Study notes: this file mixes protocol, parsing helpers, and userspace-facing log format; keep those roles distinct.

## `sources/bpf-next/include/xen/interface/xen.h`
- Purpose: core Xen guest ABI header: hypercall numbers, virtual interrupt numbers, MMU/MMUEXT command definitions, shared-memory structures, boot `start_info`, and common domain types.
- Important symbols: `__HYPERVISOR_*` vector numbers, `VIRQ_*`, `MMU_*`, `MMUEXT_*`, `VMASST_*`, `domid_t` reserved IDs, `struct mmu_update`, `multicall_entry`, `vcpu_time_info`, `vcpu_info`, `shared_info`, `start_info`, `dom0_vga_console_info`, `tmem_op`.
- Dependencies/integration: foundational include for most Xen public headers; arch-specific pieces come from `<asm/xen/interface.h>`.
- Risks: this is the main ABI surface, and many comments encode required sequencing rules, especially for page-table construction/pinning. Shared structs such as `shared_info` and `start_info` are layout-sensitive across guest/hypervisor boundary.
- Study notes: the long MMU comments are essential, not optional documentation; they explain legal update patterns.

## `sources/bpf-next/include/xen/interface/xenpmu.h`
- Purpose: Xen PMU virtualization ABI for mode/feature control and shared PMU interrupt data.
- Important symbols: `XENPMU_*` op selectors, version constants, `struct xen_pmu_params`, PMU mode bits `XENPMU_MODE_*`, feature flag `XENPMU_FEATURE_INTEL_BTS`, and shared `struct xen_pmu_data`.
- Dependencies/integration: includes `"xen.h"` and relies on arch-specific `struct xen_pmu_arch` from included arch headers.
- Risks: `xen_pmu_data` contains arch-dependent writable/read-only substructure semantics not visible here. Privileged vs non-privileged guests receive different `domain_id`/`pcpu_id` meanings.
- Study notes: useful as the top-level control plane; architecture-specific PMU payload needs a second header.

## `sources/bpf-next/include/xen/mem-reservation.h`
- Purpose: Linux-side helpers for Xen memory reservation operations and page scrubbing.
- Important symbols: global `xen_scrub_pages`, inline `xenmem_reservation_scrub_page()`, conditional PVMMU mapping update/reset wrappers, and exported reservation ops `xenmem_reservation_increase/decrease`.
- Dependencies/integration: depends on Linux page/highmem APIs and `xen/page.h`; wrappers call arch/PV implementations only when `CONFIG_XEN_HAVE_PVMMU` and `xen_pv_domain()` are true.
- Risks: behavior is config- and runtime-gated, so non-PV paths silently no-op. Scrubbing depends on `xen_scrub_pages`, which affects security/performance tradeoff.
- Study notes: this is not public Xen ABI; it is Linux glue over Xen memory reservation flows.

## `sources/bpf-next/include/xen/page.h`
- Purpose: Linux Xen page-size and PFN/page conversion helpers.
- Important symbols: `XEN_PAGE_SHIFT/SIZE/MASK`, `xen_pfn_to_page`, `page_to_xen_pfn`, `XEN_PFN_PER_PAGE`, `XEN_PFN_DOWN/UP`, `xen_page_to_gfn`, `struct xen_memory_region`, globals `xen_extra_mem` and `xen_released_pages`.
- Dependencies/integration: bridges Linux `PAGE_SIZE` world with Xen’s fixed 4 KiB hypercall page unit; includes arch Xen page helpers.
- Risks: comments explicitly assume `PAGE_SIZE` is a multiple of `XEN_PAGE_SIZE`; conversions rely on shift arithmetic and would misbehave if that assumption changed.
- Study notes: this header is foundational for any code translating between Linux page units and Xen PFNs/GFNs.

## `sources/bpf-next/include/xen/pci.h`
- Purpose: Linux Xen PCI ownership/reset helper declarations with dom0-only real implementations.
- Important symbols: `xen_reset_device`, `xen_find_device_domain_owner`, `xen_register_device_domain_owner`, `xen_unregister_device_domain_owner`.
- Dependencies/integration: gated by `CONFIG_XEN_DOM0`; non-dom0 builds get static inline stubs returning `-1`.
- Risks: callers must handle stubbed failure behavior on non-dom0 configs. Return-value contract is minimal in this header.
- Study notes: small capability surface; actual behavior lives elsewhere.

## `sources/bpf-next/include/xen/platform_pci.h`
- Purpose: constants and helpers for Xen PV-on-HVM platform PCI I/O port protocol and unplug policy.
- Important symbols: `XEN_IOPORT_*` offsets, unplug flags `XEN_UNPLUG_*`, helper predicates `xen_must_unplug_nics()`, `xen_must_unplug_disks()`, and PV-device presence helpers.
- Dependencies/integration: configuration-sensitive; some helpers are real externs under `CONFIG_XEN_PVHVM`, otherwise compile-time fallbacks based on `CONFIG_XEN`.
- Risks: I/O port offsets intentionally alias based on access width, so misuse of width would hit different semantics. Device-presence helpers vary sharply by config.
- Study notes: read as boot/platform negotiation glue rather than generic PCI API.

## `sources/bpf-next/include/xen/swiotlb-xen.h`
- Purpose: Linux Xen DMA/SWIOTLB interface declarations.
- Important symbols: `xen_dma_sync_for_cpu`, `xen_dma_sync_for_device`, and exported `xen_swiotlb_dma_ops`.
- Dependencies/integration: includes generic Linux SWIOTLB and arch Xen SWIOTLB headers; used where Xen-specific DMA map ops are installed.
- Risks: no inline guards here; callers need matching config/runtime setup elsewhere.
- Study notes: this header is thin but points to the DMA abstraction boundary for Xen guests.

## `sources/bpf-next/include/xen/xen-front-pgdir-shbuf.h`
- Purpose: frontend helper API for Xen shared buffers described by a grant-backed page directory.
- Important symbols: `struct xen_front_pgdir_shbuf`, config struct `xen_front_pgdir_shbuf_cfg`, lifecycle functions `alloc/get_dir_start/map/unmap/free`, internal mode switch `be_alloc`, and backend map handles.
- Dependencies/integration: depends on Linux kernel types, Xen grant-table types, and `struct xenbus_device`; intended for frontend/backend shared-memory protocols that need directory pages plus payload pages.
- Risks: semantics differ depending on whether backend allocates the buffer (`be_alloc`); `num_grefs` counts different things in each mode. Consumers must pair map/unmap and free correctly.
- Study notes: comments are unusually clear about ownership and grant-reference counting; follow them literally.

## `sources/bpf-next/include/xen/xen-ops.h`
- Purpose: central Linux Xen operations interface for suspend/resume, runstate/time, shutdown, foreign frame remapping, and miscellaneous Xen runtime helpers.
- Important symbols: per-CPU `xen_vcpu`/`xen_vcpu_id`, remap APIs `xen_remap_pfn`, `xen_xlate_remap_gfn_array`, inline wrappers `xen_remap_domain_gfn_array/mfn_array/gfn_range`, suspend hooks, `xen_running_on_version_or_later`, preemptible-hypercall markers, and `xen_virtio_restricted_mem_acc`.
- Dependencies/integration: pulls in Linux notifier/EFI/virtio support plus Xen runtime headers; many functions are config-dependent stubs.
- Risks: remap behavior diverges for PV vs auto-translated guests, and some wrappers `BUG_ON` invalid inputs (`err_ptr == NULL` on PV GFN-array path). Several functions are unavailable outside specific configs and return `-EOPNOTSUPP`.
- Study notes: this is a Linux-facing façade over multiple Xen subsystems; study runtime/config gating first.

## `sources/bpf-next/include/xen/xen.h`
- Purpose: Linux-side Xen environment detection and high-level guest helpers.
- Important symbols: `enum xen_domain_type`, predicates `xen_domain()`, `xen_pv_domain()`, `xen_hvm_domain()`, `xen_pvh_domain()`, `xen_initial_domain()`, globals like `xen_start_flags`, PV PCI possibility flag, PVH startup info, unpopulated-page helpers, and `xen_processor_present`.
- Dependencies/integration: wraps arch feature detection and includes both public Xen ABI and Linux Xen-specific APIs. Many branches are compile-time stubs.
- Risks: behavior changes materially by config (`CONFIG_XEN`, `CONFIG_X86`, `CONFIG_XEN_DOM0`, `CONFIG_XEN_UNPOPULATED_ALLOC`). Some stub paths `BUG()` if called without required support.
- Study notes: this is the usual entry point for “what Xen mode am I in?” checks inside Linux.

## `sources/bpf-next/include/xen/xenbus.h`
- Purpose: Linux XenBus driver framework and XenStore client API.
- Important symbols: `struct xenbus_watch`, `struct xenbus_device`, `struct xenbus_driver`, transaction type `xenbus_transaction`, filesystem/XenStore APIs (`xenbus_read/write/printf/gather/...`), watch registration helpers, ring/event-channel setup helpers, state transition `xenbus_switch_state`, and globals `xen_store_interface`, `xen_store_evtchn`.
- Dependencies/integration: bridges Linux device model with public XenBus/XenStore wire headers. Frontend/backend drivers register through `xenbus_register_frontend/backend`.
- Risks: callbacks run in process context but watch enqueue filtering can happen under spinlock. Device state, otherend state, and XenStore lifetime are asynchronous; consumers must handle disappearance and suspend/resume.
- Study notes: this is the main Linux integration layer above the smaller public `io/xenbus.h` state enum.

## `sources/bpf-next/include/xen/xenbus_dev.h`
- Purpose: ioctl definitions for `/dev/xen/xenbus_backend`.
- Important symbols: `IOCTL_XENBUS_BACKEND_EVTCHN` and `IOCTL_XENBUS_BACKEND_SETUP`.
- Dependencies/integration: Linux ioctl encoding only; intended for userspace/backend tooling.
- Risks: ABI is just command numbers here; semantics live elsewhere, so this header alone is insufficient to implement a client safely.
- Study notes: extremely small but user-visible ABI.

## `sources/bpf-next/init/Kconfig`
- Purpose: top-level kernel initialization/general-setup Kconfig for toolchain capability detection, core init features, compression choice, namespaces/cgroups, scheduler/accounting toggles, and many baseline kernel options.
- Important symbols/configuration: compiler/linker version symbols (`CC_IS_GCC`, `CLANG_VERSION`, `LD_IS_LLD`, `RUSTC_VERSION`), capability probes (`CC_HAS_*`, `LD_*`), boot/init options (`BLK_DEV_INITRD`, `BOOT_CONFIG`, `INITRAMFS_*`), optimization level choice, and broad subsystem toggles such as `CGROUPS`, `NAMESPACES`, `PERF_EVENTS`, `RUST`.
- Dependencies/integration: drives build-time feature gating across the tree; includes many subordinate Kconfig files via `source`.
- Risks: many symbols are derived from shell probes, so build reproducibility depends on toolchain environment. Some defaults depend on exact compiler versions; changing toolchains can silently alter config visibility or defaults.
- Study notes: for this subset, pay attention to options directly referenced by `init/Makefile` and `init/*.c` (`CONFIG_BLK_DEV_INITRD`, `CONFIG_INITRAMFS_TEST`, `CONFIG_TMPFS`, `CONFIG_ROOT_NFS`, `CONFIG_CIFS_ROOT`, etc.).

## `sources/bpf-next/init/Makefile`
- Purpose: build rules for the `init/` directory and generation of `UTS_VERSION`.
- Important symbols/configuration: `ccflags-y := -fno-function-sections -fno-data-sections`, object selection for `initramfs.o`/`noinitramfs.o`, `mounts-y` composition, `smp-flag-*`, `preempt-flag-*`, and `filechk_uts_version` used for temporary and final `utsversion` headers.
- Dependencies/integration: depends on `CONFIG_BLK_DEV_INITRD`, `CONFIG_GENERIC_CALIBRATE_DELAY`, `CONFIG_INITRAMFS_TEST`, SMP/preemption configs, and build scripts like `scripts/build-version`.
- Risks: `UTS_VERSION` is truncated to 64 bytes via `cut -b -64`, so long timestamps/build strings are silently clipped. The temporary vs final header split means `version.o` and `version-timestamp.o` intentionally see different headers.
- Study notes: this file explains how init objects are selected and how kernel version strings become build artifacts.

## `sources/bpf-next/init/calibrate.c`
- Purpose: generic boot-time loops-per-jiffy calibration.
- Important symbols: globals `lpj_fine`, `preset_lpj`; boot param parser `lpj_setup`; calibration paths `calibrate_delay_direct()`, `calibrate_delay_converge()`, weak hooks `calibrate_delay_is_known()` and `calibration_delay_done()`, per-CPU `cpu_loops_per_jiffy`, and main entry `calibrate_delay()`.
- Dependencies/integration: uses timer/jiffies infrastructure, optional `read_current_timer()` via `ARCH_HAS_READ_CURRENT_TIMER`, SMP CPU IDs, and sets global `loops_per_jiffy`.
- Risks: direct calibration explicitly tries to filter SMI/asynchronous noise, but still may fail and fall back. `printed` is static-global, so only first calibration prints the full message even on later CPUs.
- Study notes: the code prefers preset, timer-derived, or arch-known values before active calibration; that order matters for boot speed and correctness.

## `sources/bpf-next/init/do_mounts.c`
- Purpose: early root-filesystem selection and mounting logic, including block, NFS, CIFS, and nodev roots, plus pivot to the final root.
- Important symbols: globals `root_mountflags`, `ROOT_DEV`, boot-param handlers for `ro/rw/root=/rootwait/rootflags/rootfstype/rootdelay`, helpers `do_mount_root`, `mount_root_generic`, `mount_nfs_root`, `mount_cifs_root`, `mount_nodev_root`, `mount_block_root`, `wait_for_root`, `parse_root_device`, `prepare_namespace`, `init_rootfs`, and `rootfs_fs_type`.
- Dependencies/integration: uses init syscalls (`init_mount`, `init_chdir`, `init_pivot_root`, `init_umount`), device probing, MD autodetect, initrd support, and filesystem type enumeration.
- Risks: root wait can be indefinite (`-1`) or timeout-based; bad `root=` with `rootwait` disables waiting. `mount_root_generic()` retries read-only after writeable failure and panics with filesystem/partition diagnostics when all candidates fail.
- Study notes: `rootfs` can become `tmpfs` only under narrow conditions in `init_rootfs()`, otherwise `ramfs`; that decision affects earliest userspace environment.

## `sources/bpf-next/init/do_mounts.h`
- Purpose: shared declarations/helpers for early mount and initrd code.
- Important symbols: prototypes for `mount_root_generic`, `mount_root`, `root_mountflags`, inline `create_dev`, config-gated `rd_load_image()` and `initrd_load()`, plus `init_flush_fput()`.
- Dependencies/integration: wraps init-specific syscall helpers and block/root device headers.
- Risks: `create_dev()` unlinks first, then recreates the node; callers rely on initramfs/rootfs context where these init syscalls are available.
- Study notes: tiny header, but it centralizes the config stubs used by the mount/initrd sources.

## `sources/bpf-next/init/do_mounts_initrd.c`
- Purpose: legacy initrd loading path and early `initrd`/`initrdmem` parameter parsing.
- Important symbols: globals `initrd_start/end`, `phys_initrd_start/size`, `mount_initrd`, boot params `noinitrd`, `initrdmem`, `initrd`, and function `initrd_load()`.
- Dependencies/integration: uses `rd_load_image()` from `do_mounts_rd.c`, creates `/dev/ram`, consumes `/initrd.image`, and emits deprecation warnings.
- Risks: both `noinitrd` and initrd-based boot are explicitly deprecated here; warning text says removal is planned. `early_initrd()` simply aliases `early_initrdmem()`, so both parameters share parsing behavior.
- Study notes: this is compatibility code; modern path is initramfs, not this RAM-disk loader.

## `sources/bpf-next/init/do_mounts_rd.c`
- Purpose: identify, optionally decompress, and load a legacy RAM disk image from `/initrd.image` into `/dev/ram`.
- Important symbols: `rd_image_start`, deprecated `ramdisk_start=` parser, `identify_ramdisk_image()`, `nr_blocks()`, `rd_load_image()`, decompression callbacks `compr_fill/compr_flush`, error handler, and `crd_load()`.
- Dependencies/integration: recognizes multiple filesystem magics and compression formats, uses `decompress_method()`/`decompress_fn`, and writes through `kernel_write()` to the ramdisk file.
- Risks: legacy/deprecated boot path again. Detection logic is heuristic by magic numbers and offsets; unsupported decompressor configuration is fatal for compressed images. Copy loop breaks after first disk chunk, reflecting old multi-disk assumptions rather than general streaming.
- Study notes: the return contract from `identify_ramdisk_image()` is subtle: `>0` means uncompressed KiB count, `0` means compressed image, `<0` means not recognized/error.

## `sources/bpf-next/init/init_task.c`
- Purpose: static definition of PID 0/1 bootstrap task state and its companion signal/sighand/cred/group structures.
- Important symbols: `init_signals`, `init_sighand`, `init_groups`, `init_cred`, exported `init_task`, optional `init_shadow_call_stack`, and `init_thread_info` when `!CONFIG_THREAD_INFO_IN_TASK`.
- Dependencies/integration: pulls in scheduler, MM, FS, audit, NUMA, tracing, RCU, security, and many config-specific initializers/macros.
- Risks: this is structure-layout-sensitive kernel bootstrap state; every config block changes the static initializer surface. Reference counts are intentionally nontrivial (`init_groups` usage 2, `init_task` usage 2, `init_cred` usage 4) and should not be “simplified” casually.
- Study notes: best read alongside the definitions of `task_struct`, `signal_struct`, and `cred`; this file is mostly declarative initialization rather than logic.
