## `sources/bpf-next/include/linux/fs/super.h`
Purpose: inline VFS helpers around `struct super_block` write-freeze coordination, blocksize helpers, and encoding queries.
Key symbols/config: `sb_start_write/pagefault/intwrite()`, matching `sb_end_*()`, trylock variants, `sb_write_started()`, `DEFINE_GUARD(super_write, ...)`, `sb_rdonly()`, `sb_is_blkdev_sb()`, `sb_encoding()/sb_same_encoding()` gated by `CONFIG_UNICODE`, plus `freeze_super()` / `thaw_super()` declarations.
Dependencies/integration: builds directly on `super_types.h` freeze levels and `percpu_rw_semaphore`; intended to wrap filesystem mutation paths before inode or mount locks.
Risks/study notes: lock ordering is explicit and critical; misuse of `level - 1` indexing or unpaired start/end calls can break freeze semantics. `sb_same_encoding()` treats pointer equality as fast path but falls back to version/flags match only.

## `sources/bpf-next/include/linux/fs/super_types.h`
Purpose: defines the core superblock data model, freeze ownership model, VFS superblock ops, and public/internal `SB_*` flags.
Key symbols/config: freeze state enums `SB_UNFROZEN..SB_FREEZE_COMPLETE`, `struct sb_writers`, `enum freeze_holder`, `struct super_operations`, and the large `struct super_block` with optional `CONFIG_SECURITY`, `CONFIG_FS_ENCRYPTION`, `CONFIG_FS_VERITY`, `CONFIG_UNICODE`, `CONFIG_FSNOTIFY` fields.
Dependencies/integration: central ABI-like header for VFS and filesystems; `super.h`, fsnotify, fscrypt, quota, export, writeback, and mount code all hang off these fields and callbacks.
Risks/study notes: layout is randomized via `__randomize_layout`, so consumers must use field names only. Several comments document VFS-only fields and cache-locality assumptions; `s_writers`/freeze counts and `s_iflags` bits are especially important when tracing mount/freeze behavior.

## `sources/bpf-next/include/linux/fs_api.h`
Purpose: compatibility shim that just includes `<linux/fs.h>`.
Key symbols/config: none beyond the include.
Dependencies/integration: used where code wants a stable filesystem API umbrella header.
Risks/study notes: no local semantics; follow into `fs.h` for anything substantive.

## `sources/bpf-next/include/linux/fs_context.h`
Purpose: mount/reconfigure context API for the modern filesystem mount path.
Key symbols/config: `enum fs_context_purpose`, `enum fs_context_phase`, `enum fs_value_type`, `struct fs_parameter`, `struct fs_context`, `struct fs_context_operations`, tree acquisition helpers (`get_tree_*`), parse helpers, and `fc_log`/`infof`/`warnf`/`errorf` logging macros.
Dependencies/integration: VFS mount code, filesystems implementing `parse_param/get_tree/reconfigure`, LSM via `security`, and userspace `fsopen/fspick/fsmount` flows.
Risks/study notes: `phase` and `purpose` encode a state machine; filesystems must respect ownership of `fs_private`, `need_free`, and superblock flag masks. Logging is buffered/shared, so callers should use the provided macros rather than ad hoc error strings.

## `sources/bpf-next/include/linux/fs_dirent.h`
Purpose: stable dirent/on-disk file-type conversion contract shared by multiple filesystems.
Key symbols/config: `DT_*`, `FT_*`, `S_DT()`/`S_DT_MASK`, and conversion helpers `fs_ftype_to_dtype()`, `fs_umode_to_ftype()`, `fs_umode_to_dtype()`.
Dependencies/integration: VFS `getdents(2)`/`readdir(3)` exposure and any filesystem reusing this common 3-bit on-disk type encoding.
Risks/study notes: comments are strict that these definitions must not change because they affect userspace ABI and on-disk format. Whiteouts are called out as surfaced as `DT_CHR`, not a distinct on-disk `FT_*`.

## `sources/bpf-next/include/linux/fs_parser.h`
Purpose: declarative filesystem mount parameter parser interface.
Key symbols/config: `struct constant_table`, `struct fs_parameter_spec`, `struct fs_parse_result`, parser function type `fs_param_type`, built-in validators (`fs_param_is_bool/u32/...`), `__fs_parse()`, `fs_lookup_param()`, `lookup_constant()`, and `fsparam_*` descriptor macros.
Dependencies/integration: sits on top of `fs_context`; filesystems define spec arrays and call `fs_parse()` from their `parse_param` implementations.
Risks/study notes: option specs are compact but flag-sensitive (`fs_param_neg_with_no`, `fs_param_can_be_empty`, deprecation). `CONFIG_VALIDATE_FS_PARSER` only validates descriptions when enabled, so malformed tables may otherwise fail later.

## `sources/bpf-next/include/linux/fs_pin.h`
Purpose: small API for mount/superblock “pins” that block teardown until released.
Key symbols/config: `struct fs_pin` with waitqueue, list hooks, completion flag, and `kill` callback; `init_fs_pin()`, `pin_remove()`, `pin_insert()`, `pin_kill()`.
Dependencies/integration: integrates with `vfsmount` and superblock pin lists via `s_list`/`m_list`.
Risks/study notes: `init_fs_pin()` does not initialize `done`; callers must understand lifetime rules around asynchronous `kill()` and wakeups.

## `sources/bpf-next/include/linux/fs_stack.h`
Purpose: helpers for stackable filesystems to mirror inode attributes without requiring `i_rwsem`.
Key symbols/config: externs `fsstack_copy_attr_all()` / `fsstack_copy_inode_size()`, plus inline atime/time copy helpers.
Dependencies/integration: used by overlay/stacking-style filesystems to propagate lower inode metadata to upper inodes.
Risks/study notes: only timestamps are handled inline here; broader attribute copy semantics live out-of-line. The comment explicitly says these functions do not require `i_rwsem`, which matters for lock reasoning.

## `sources/bpf-next/include/linux/fs_struct.h`
Purpose: per-task filesystem context (`root`, `pwd`, `umask`) definition and accessors.
Key symbols/config: `struct fs_struct`, lifecycle helpers (`copy_fs_struct`, `free_fs_struct`, `unshare_fs_struct`, `exit_fs`), setters, `get_fs_root()`, `get_fs_pwd()`, `current_chrooted()`, `current_umask()`.
Dependencies/integration: task management, path lookup, chroot/chdir, and fork/unshare logic.
Risks/study notes: root/pwd reads use `read_seqlock_excl()` and immediately `path_get()`, so consumers should note seqlock-based consistency rather than mutex protection. `current_umask()` is a raw access.

## `sources/bpf-next/include/linux/fscache-cache.h`
Purpose: backend-facing FS-Cache cache-provider interface.
Key symbols/config: `enum fscache_cache_state`, `struct fscache_cache`, `struct fscache_cache_ops`, global workqueue/waitqueue, cache/volume/cookie reference helpers, and stats macros under `CONFIG_FSCACHE_STATS`.
Dependencies/integration: consumed by cache backend implementations; coupled to `fscache.h` front-end cookies and `netfs_cache_resources`.
Risks/study notes: object accounting via `fscache_count_object()` / `uncount_object()` gates cache withdrawal; missing decrements can stall teardown. `fscache_cookie_state()` uses acquire semantics, signaling concurrency sensitivity.

## `sources/bpf-next/include/linux/fscache.h`
Purpose: network-filesystem-facing FS-Cache API with feature-gated inline stubs.
Key symbols/config: compile-time availability macros, `enum fscache_want_state`, `enum fscache_cookie_state`, `struct fscache_volume`, `struct fscache_cookie`, acquire/use/release/update/invalidate helpers, read/write operation wrappers, and cache writeback helpers.
Dependencies/integration: depends on `netfs.h`, `writeback.h`, and backend `netfs_cache_ops`; netfs code uses these wrappers to stay buildable with or without FS-Cache.
Risks/study notes: many wrappers silently return `NULL` or `-ENOBUFS` when unavailable; callers must treat “cache absent” as normal, not fatal. State/flag fields are dense and concurrency-heavy; invalidation and local-write flags are key when studying cache coherency.

## `sources/bpf-next/include/linux/fscrypt.h`
Purpose: primary filesystem encryption integration header, with full API under `CONFIG_FS_ENCRYPTION` and extensive no-op/error stubs otherwise.
Key symbols/config: `FSCRYPT_CONTENTS_ALIGNMENT`, `struct fscrypt_operations`, filename structs, inode info accessors with acquire ordering, dentry helpers, page/bounce-page helpers, policy/key/ioctl APIs, lookup/rename/link/setattr/symlink preparation helpers, and inline-crypto hooks under `CONFIG_FS_ENCRYPTION_INLINE_CRYPT`.
Dependencies/integration: attaches to `super_block->s_cop`, inode encryption info, dentry revalidation, bio/block-layer crypto, and mount-parameter parsing for dummy policies.
Risks/study notes: this header encodes many semantic gates based on `IS_ENCRYPTED()`, key availability, and config options; callers must not assume operations succeed just because the inode is encrypted. Several helpers rely on memory-ordering guarantees (`smp_load_acquire`, paired `cmpxchg_release`) and on correct dentry flag handling for no-key names.

## `sources/bpf-next/include/linux/fserror.h`
Purpose: filesystem error reporting event interface.
Key symbols/config: `enum fserror_type`, `struct fserror_event`, lifecycle hooks `fserror_mount/unmount()`, `fserror_report()`, and convenience wrappers for I/O loss, metadata, and shutdown.
Dependencies/integration: connects superblocks/inodes to deferred error reporting via `work_struct`; `super_operations.report_error` in `super_types.h` is the visible consumer hook.
Risks/study notes: wrapper comments clarify `error` must be negative errno. The API is intentionally generic; visible code does not define ownership/lifetime beyond workqueue embedding.

## `sources/bpf-next/include/linux/fsi-occ.h`
Purpose: OCC-over-FSI request/response interface for IBM service processors.
Key symbols/config: OCC response code constants, `OCC_MAX_RESP_WORDS`, `fsi_occ_submit()`.
Dependencies/integration: depends only on `struct device`; likely layered over the broader FSI bus.
Risks/study notes: response buffer sizing is caller-managed via `resp_len`; header exposes protocol status values but not framing format.

## `sources/bpf-next/include/linux/fsi-sbefifo.h`
Purpose: SBEFIFO FSI client command interface.
Key symbols/config: command IDs for OCC SRAM/FFDC access, `SBEFIFO_MAX_FFDC_SIZE`, `sbefifo_submit()`, `sbefifo_parse_status()`.
Dependencies/integration: tied to `struct device` and big-endian `__be32` command/response words.
Risks/study notes: endian correctness matters here. `sbefifo_parse_status()` suggests protocol-specific data-length extraction; callers must not assume raw response length equals payload length.

## `sources/bpf-next/include/linux/fsi.h`
Purpose: public FSI bus device/driver model.
Key symbols/config: `struct fsi_device`, driver data accessors, device I/O primitives (`fsi_device_read/write/peek`), `struct fsi_device_id`, `struct fsi_driver`, `module_fsi_driver()`, direct slave APIs, device-type enum, and dynamic minor allocation helpers.
Dependencies/integration: plugs into Linux device model via embedded `struct device`; specific clients like OCC/SBEFIFO sit on top.
Risks/study notes: address/size fields are bus-resource level, not opaque handles. Driver/device matching is simple engine_type/version matching, with `FSI_VERSION_ANY` convenience macros.

## `sources/bpf-next/include/linux/fsl-diu-fb.h`
Purpose: Freescale DIU framebuffer userspace/kernel interface and register layout.
Key symbols/config: ioctl payload structs and commands (`MFB_SET_*`, old pixfmt compat constants), kernel-only `struct diu_ad` descriptor layout, `struct diu` MMIO map, and mode constants `MFB_MODE0/1`.
Dependencies/integration: userspace ABI for framebuffer control plus in-kernel driver access to packed big-/little-endian descriptor/register fields.
Risks/study notes: ioctl backward-compatibility is explicit because historic command encodings were wrong. Packed hardware structs and mixed endianness fields make alignment and access method correctness important.

## `sources/bpf-next/include/linux/fsl/bestcomm/ata.h`
Purpose: task-specific BestComm ATA DMA interface.
Key symbols/config: `struct bcom_ata_bd` and task lifecycle helpers `bcom_ata_init`, `*_prepare`, `reset_bd`, `release`.
Dependencies/integration: thin specialization layer over generic BestComm task infrastructure.
Risks/study notes: no status-bit definitions here, so interpretation lives elsewhere. This header is pure contract, not policy.

## `sources/bpf-next/include/linux/fsl/bestcomm/bestcomm.h`
Purpose: public generic BestComm task/BD queue API.
Key symbols/config: `struct bcom_bd`, `struct bcom_task`, task enable/disable externs, queue helpers (`bcom_queue_empty/full`), descriptor access (`bcom_get_bd`), and producer/consumer helpers (`bcom_prepare_next_buffer`, `bcom_submit_next_buffer`, `bcom_retrieve_buffer`).
Dependencies/integration: common API consumed by task-specific ATA/FEC/general-BD drivers.
Risks/study notes: ring indices are manually managed and rely on `mb()` before setting `BCOM_BD_READY`; ordering bugs would corrupt DMA visibility. `bcom_get_bd()` intentionally pointer-arithmetics across variable-size descriptors.

## `sources/bpf-next/include/linux/fsl/bestcomm/bestcomm_priv.h`
Purpose: private BestComm engine/task-image definitions and low-level register helpers.
Key symbols/config: engine geometry constants, `struct bcom_tdt`, `struct bcom_engine`, task image header, descriptor opcode/pragma fields, initiator IDs/priorities, task allocation/image loading APIs, and inline MMIO helpers manipulating `bcom_eng`.
Dependencies/integration: intended for the core BestComm engine and intermediate layers, not client drivers; depends on OF, MPC52xx SDMA registers, SRAM support.
Risks/study notes: many helpers dereference global `bcom_eng`, so initialization ordering is critical. Pragma/initiator fields are hardware-specific bit encodings; mistakes here alter DMA execution semantics directly.

## `sources/bpf-next/include/linux/fsl/bestcomm/fec.h`
Purpose: BestComm task interface for MPC52xx FEC Ethernet RX/TX.
Key symbols/config: `struct bcom_fec_bd`, TX/RX status bit definitions including `BCOM_FEC_RX_BD_ERRORS`, and init/reset/release entry points for RX and TX tasks.
Dependencies/integration: specialized layer on top of generic BestComm queueing, targeting FEC FIFOs.
Risks/study notes: RX status packs both frame-length and error bits; consumers must mask carefully. Separate task init/reset paths imply distinct DMA programs for TX vs RX.

## `sources/bpf-next/include/linux/fsl/bestcomm/gen_bd.h`
Purpose: generic BestComm buffer-descriptor task interface plus PSC wrappers.
Key symbols/config: `struct bcom_gen_bd`, RX/TX init/reset/release APIs with explicit FIFO/initiator/IPR parameters, and `bcom_psc_gen_bd_*` helpers.
Dependencies/integration: reusable DMA tasks for generic peripherals, especially PSC serial blocks.
Risks/study notes: caller supplies initiator/priority, so misconfiguration can map the task to the wrong hardware trigger.

## `sources/bpf-next/include/linux/fsl/bestcomm/sram.h`
Purpose: SRAM allocator/address-translation layer used by BestComm.
Key symbols/config: `struct bcom_sram`, global `bcom_sram`, init/cleanup/allocation APIs, and inline VA<->PA conversions.
Dependencies/integration: depends on `rheap`, MMU definitions, and device-tree SRAM node setup; used by BestComm engine/task-image storage.
Risks/study notes: global singleton design means callers rely on prior init. Address translation assumes allocations are within the managed SRAM window only.

## `sources/bpf-next/include/linux/fsl/edac.h`
Purpose: tiny platform-data definition for Freescale EDAC PCI support.
Key symbols/config: `struct mpc85xx_edac_pci_plat_data` with only `of_node`.
Dependencies/integration: platform glue between OF and EDAC driver.
Risks/study notes: minimal header; all real behavior is elsewhere.

## `sources/bpf-next/include/linux/fsl/enetc_mdio.h`
Purpose: ENETC MDIO/PCS register definitions and optional MDIO access API.
Key symbols/config: PCS register offsets/bitfields, `enum enetc_pcs_speed`, `struct enetc_mdio_priv`, and `enetc_mdio_read/write_c22/c45()` plus `enetc_hw_alloc()` gated by `CONFIG_FSL_ENETC_MDIO`.
Dependencies/integration: PHY/MDIO subsystem plus ENETC hardware abstraction.
Risks/study notes: 2.5G SGMII intentionally aliases the 1G speed encoding because of SerDes PLL assumptions; that comment is important for debugging link mode setup. Stubbed-out builds return `-EINVAL`/`ERR_PTR(-EINVAL)`.

## `sources/bpf-next/include/linux/fsl/ftm.h`
Purpose: register map and bit definitions for NXP/Freescale FlexTimer Module.
Key symbols/config: register offsets, control/status/quad-decoder/fault/channel bit macros, `FTM_CSC()` / `FTM_CV()` address calculators, and `FTM_PS_MAX`.
Dependencies/integration: timer/PWM/quadrature decoder drivers program MMIO using these constants.
Risks/study notes: errata note says `PHAFLTREN/PHBFLTREN` are effectively tied low in quadrature mode; code using those bits would be misleading.

## `sources/bpf-next/include/linux/fsl/guts.h`
Purpose: register layout and helper macros for Freescale GUTS/RCPM SoC control blocks.
Key symbols/config: large packed `struct ccsr_guts`, PMUX/DMACR/CLKDVDR bit macros, PPC86xx helper functions `guts_set_dmacr()` / `guts_set_pmuxcr_dma()`, and `struct ccsr_rcpm_v1/v2` low-power register maps.
Dependencies/integration: SoC/platform code, DMA muxing, pinmux, low-power and clock control.
Risks/study notes: comments warn that not all registers exist on all chips; consumers must know their SoC variant. Access helpers use big-endian MMIO update patterns, so direct raw writes elsewhere would be risky.

## `sources/bpf-next/include/linux/fsl/mc.h`
Purpose: major public API for the Freescale/NXP Management Complex bus and MC command portal model.
Key symbols/config: `struct fsl_mc_driver`, resource pool enums, `struct fsl_mc_resource`, IRQ wrapper, object descriptors, `struct fsl_mc_device`, MC command header encoding/decoding helpers, `struct fsl_mc_io`, bus/portal/object/IRQ APIs, bus type predicates, and DPBP/DPCON control APIs.
Dependencies/integration: deep integration with Linux device model, IRQ domains/MSI, DMA/IOMMU, and the MC firmware command protocol via `struct fsl_mc_command` from UAPI.
Risks/study notes: token/cmd header endianness handling is explicit and central. `fsl_mc_io` locking differs between atomic and non-atomic portals; callers must honor that contract or race MC commands.

## `sources/bpf-next/include/linux/fsl/netc_global.h`
Purpose: tiny NETC MMIO accessor wrapper.
Key symbols/config: `netc_read()` / `netc_write()` around `ioread32/iowrite32`.
Dependencies/integration: shared by NETC-family drivers wanting a common accessor abstraction.
Risks/study notes: no endianness abstraction beyond native 32-bit MMIO helpers.

## `sources/bpf-next/include/linux/fsl/ntmp.h`
Purpose: public NTMP/NETC table-management interface for MAC filter and RSS table operations.
Key symbols/config: MAFT key/config structs, CDBR register bundle, table version structs, software ring descriptor structs, `struct ntmp_user`, `struct maft_entry_data`, and APIs `ntmp_init_cbdr()`, `ntmp_maft_*`, `ntmp_rsst_*` gated by `CONFIG_NXP_NETC_LIB`.
Dependencies/integration: NETC control-BD ring management, DMA-backed command rings, device model, and Ethernet address/table programming.
Risks/study notes: stubbed-out disabled-config functions all return success/zero, which can hide missing functionality if callers do not gate by config. Ring ordering is serialized by `ring_lock`.

## `sources/bpf-next/include/linux/fsl/ptp_qoriq.h`
Purpose: QorIQ PTP hardware clock register map and driver-facing API.
Key symbols/config: register-group structs, register offsets, extensive timer/event bit definitions, `struct ptp_qoriq_registers`, `struct ptp_qoriq`, endian-specific read/write helpers, and driver APIs for init/free/adjtime/enable/ISR.
Dependencies/integration: PTP clock framework, IRQ handling, and SoC-specific timer hardware.
Risks/study notes: `struct ptp_qoriq` stores function pointers for endian-specific access, so callers should follow that abstraction consistently. Feature booleans (`extts_fifo_support`, `fiper3_support`, `etsec`) imply hardware variant branching in implementation.

## `sources/bpf-next/include/linux/fsl_devices.h`
Purpose: legacy-ish Freescale platform-data definitions for USB, SPI, PCMCIA, and deep-sleep detection.
Key symbols/config: USB controller/PHY mode enums, `struct fsl_usb2_platform_data`, port-enable flags, `struct fsl_spi_platform_data` and SPI mode flags, `struct mpc8xx_pcmcia_ops`, `fsl_deep_sleep()`.
Dependencies/integration: platform-device based drivers rather than newer pure-DT discovery paths.
Risks/study notes: `fsl_usb2_platform_data` is dense with erratum flags and suspend-save fields; board code must populate it carefully. `fsl_deep_sleep()` compiles to a stub unless both PPC83xx and suspend support are enabled.

## `sources/bpf-next/include/linux/fsl_hypervisor.h`
Purpose: Freescale hypervisor ioctl/kernel interface bridge plus failover notifier registration.
Key symbols/config: includes UAPI header and declares `fsl_hv_failover_register()` / `unregister()`.
Dependencies/integration: notifier-chain based integration for in-kernel clients reacting to hypervisor failover events.
Risks/study notes: dual-license/commented redistribution terms stand out from surrounding GPL-only headers. No notifier event payloads are defined here; those must come from the UAPI/implementation side.

## `sources/bpf-next/include/linux/fsl_ifc.h`
Purpose: comprehensive Freescale Integrated Flash Controller register/bitfield definition and controller API.
Key symbols/config: IFC version constants; large sets of `CSPR`, `CSOR`, NAND/NOR/GPCM event/control bit macros; NAND FIR opcode enum; packed register block structs for global/runtime/NAND/NOR/GPCM spaces; controller locator helpers; `struct fsl_ifc_ctrl`; endian-aware `ifc_in/out{8,16,32}` using global `fsl_ifc_ctrl_dev`.
Dependencies/integration: NAND/NOR/GPCM flash drivers, OF/platform discovery, IRQ handling, waitqueues, and global singleton controller state.
Risks/study notes: this header is hardware-heavy and easy to misuse because many macros encode shifted values rather than masks-only. Accessors depend on global `fsl_ifc_ctrl_dev->little_endian`; using them before controller init would be unsafe.

## `sources/bpf-next/include/linux/fsldma.h`
Purpose: tiny exported API for externally starting/stopping Freescale DMA channels.
Key symbols/config: `fsl_dma_external_start(struct dma_chan *dchan, int enable)`.
Dependencies/integration: generic DMAengine `dma_chan`.
Risks/study notes: minimal contract; semantics of `enable` are implied but not documented here.

## `sources/bpf-next/include/linux/fsnotify.h`
Purpose: inline VFS-facing fsnotify hook layer for inode/dentry/path/file/mount/superblock events and permission checks.
Key symbols/config: watcher checks, `fsnotify_name/dirent/inode/parent/path/file`, permission helpers gated by `CONFIG_FANOTIFY_ACCESS_PERMISSIONS`, and event helpers for move/create/delete/link/open/close/xattr/change/mount attach/detach.
Dependencies/integration: builds on `fsnotify_backend.h`, audit, VFS dentries/inodes/files, superblock watcher accounting, and fanotify/HSM support.
Risks/study notes: many helpers intentionally fast-path out if no watchers exist, so instrumentation may disappear unless marks are present. Permission hooks explicitly assert that sb freeze write protection must not be held for some access paths, which is a subtle lock-ordering rule worth tracking.
