## `sources/bpf-next/include/linux/avf/virtchnl.h`
- Purpose: ABI header for Intel AVF VF↔PF virtchnl messaging. It defines opcode space, message payload structs, feature/capability flags, and the inline validator `virtchnl_vc_validate_vf_msg()`.
- Important symbols: `enum virtchnl_ops` is the protocol surface; `enum virtchnl_status_code` is the return domain; `VIRTCHNL_CHECK_STRUCT_LEN`/`VIRTCHNL_CHECK_UNION_LEN` enforce wire-layout sizes at compile time; `virtchnl_struct_size()` handles legacy/flexible-array sizing; `VF_IS_V10/VF_IS_V11` gates versioned behavior.
- Configuration and dependencies: uses kernel bit helpers (`BIT`, `BIT_ULL`), `struct_size()`, `_Generic`, and endianness/network types from `if_ether.h`. Many structs are clearly wire-format sensitive and padded explicitly.
- Integration role: this is a contract header shared across VF/PF drivers. Queue setup (`virtchnl_txq_info`, `virtchnl_rxq_info`), RSS/FDIR/PTP/QoS/VLAN offload negotiation, RDMA IRQ mapping, and event delivery all hang off this file.
- Risks: protocol stability is the main risk. Legacy size macros (`*_LEGACY_SIZEOF`) and flexible array sizing must stay aligned with older firmware/driver behavior. `virtchnl_vc_validate_vf_msg()` rejects zero-element variable payloads and exact-length mismatches, so any producer-side padding/version drift becomes a hard failure. Bitfield use in `virtchnl_rxq_info` and many reserved/pad fields mean compiler/layout assumptions matter.
- Study notes: follow the init path encoded in comments: `VERSION` → `RESET_VF` → `GET_VF_RESOURCES` → queue/IRQ config → enable queues. For deeper study, map each opcode to its request struct and note which responses are implicit, external-buffer based, or event-driven.

## `sources/bpf-next/include/linux/backing-dev-defs.h`
- Purpose: structural definitions for writeback/backing-device state. It is the low-level data-model header behind BDI and cgroup writeback.
- Important symbols: `struct bdi_writeback` is the core per-writeback state holder; `struct backing_dev_info` is the top-level backing device record; `enum wb_state`, `enum wb_stat_item`, and `enum wb_reason` define state bits, counters, and writeback triggers; `struct wb_completion` supports waiting on queued writeback work.
- Dependencies: pulls in list/radix-tree/rbtree/spinlock/percpu-counter/percpu-ref/flex_proportions/workqueue/kref/refcount infrastructure. Many fields only exist under `CONFIG_CGROUP_WRITEBACK`.
- Integration role: this header shapes how the VFS and writeback code track dirty inodes, throttle dirtying, attach writeback instances to memcg/blkcg, and schedule background bandwidth estimation and flushing work.
- Risks: high concurrency sensitivity. Multiple list heads, atomic bit states, percpu counters, and conditional refcounting mean callers must obey locking/ref rules exactly. The root `wb` is special-cased repeatedly, so misuse of helper functions around cgroup-enabled vs disabled builds is easy.
- Study notes: read alongside the helper API in `backing-dev.h`; the data layout explains why those helpers distinguish root wb vs cgroup wb and why `wb_waitq`, `tot_write_bandwidth`, and `dirty_ratelimit` exist.

## `sources/bpf-next/include/linux/backing-dev.h`
- Purpose: public helper/API header for `backing_dev_info` and `bdi_writeback`.
- Important symbols: lifecycle functions `bdi_alloc`, `bdi_init`, `bdi_register`, `bdi_unregister`, `bdi_put`; counter helpers `wb_stat_mod`, `wb_stat`, `wb_stat_sum`; capability bits `BDI_CAP_WRITEBACK` and `BDI_CAP_STRICTLIMIT`; cgroup-aware helpers such as `inode_cgwb_enabled`, `wb_find_current`, `wb_get_create_current`, `inode_to_wb`, and unlocked wb access transaction helpers.
- Dependencies: builds on `backing-dev-defs.h`, VFS (`fs.h`), scheduler/current task state, writeback structs, and cgroup APIs under `CONFIG_CGROUP_WRITEBACK`.
- Integration role: used by filesystem and writeback code to locate the correct wb, register BDIs, check writeback capability, and handle cgroup writeback association safely.
- Risks: the cgroup writeback helpers encode locking and RCU assumptions; `inode_to_wb()` explicitly warns under lockdep if called without one of the required locks. Callers that ignore the “must not be used by filesystems that support cgroup writeback” notes risk accounting bugs.
- Study notes: the most important conceptual split is default/root wb versus per-memcg wb. `unlocked_inode_to_wb_begin/end` is worth tracing because it shows how wb switching is synchronized without always taking inode locks.

## `sources/bpf-next/include/linux/backing-file.h`
- Purpose: helper API for stackable filesystems to operate on backing files while preserving credential/access bookkeeping.
- Important symbols: `struct backing_file_ctx` carries override cred plus optional `accessed` and `end_write` callbacks; operations include `backing_file_open`, `backing_tmpfile_open`, iter-based read/write, splice read/write, and `backing_file_mmap`.
- Dependencies: VFS file/path/uio/iocb types.
- Integration role: gives overlay/stacking filesystems a common wrapper layer for passing through to a real file while injecting credential context and post-access hooks.
- Risks: all behavior is in out-of-line implementations not shown here; correctness depends on callers supplying the right `cred` and on the hooks matching VFS expectations for access time and write completion.
- Study notes: this header is thin; the main thing to track in implementation is when `ctx->cred` is installed and when `accessed`/`end_write` fire relative to lower-file operations.

## `sources/bpf-next/include/linux/backlight.h`
- Purpose: kernel backlight class interface and core-facing driver contract.
- Important symbols: enums `backlight_update_reason`, `backlight_type`, `backlight_scale`; `struct backlight_ops` with `update_status`, optional `get_brightness`, optional `controls_device`; `struct backlight_properties`; `struct backlight_device`; helpers `backlight_update_status`, `backlight_enable`, `backlight_disable`, `backlight_is_blank`, `backlight_get_brightness`.
- Dependencies: generic device model, mutexes, optional OF support, config gating for class-device reachability.
- Integration role: display/backlight drivers register a backlight device with ops and property defaults; userspace talks via sysfs, while the core handles state transitions and blank notifications.
- Risks: locking is split between `update_lock` and `ops_lock`; drivers are told not to use them directly. `backlight_get_brightness()` intentionally returns 0 when blanked, so code that wants raw requested brightness must use `props.brightness` instead.
- Study notes: the header docs are unusually complete. The key contract is that `update_status()` should consult `backlight_is_blank()` and treat `props.max_brightness` as immutable post-registration.

## `sources/bpf-next/include/linux/badblocks.h`
- Purpose: bad-block tracking API for block/persistent-memory style devices.
- Important symbols: encoding macros `BB_*` pack offset, extent length, and ACK bit into `u64`; `struct badblocks` stores sorted extents in one page; operations `badblocks_check`, `badblocks_set`, `badblocks_clear`, `ack_all_badblocks`, `badblocks_show/store`, init/exit helpers, and `devm_init_badblocks`.
- Dependencies: seqlock, device model, sector types, page-size assumption via `MAX_BADBLOCKS`.
- Integration role: consumers maintain a compact in-memory bad-extent table, expose it through sysfs-like text interfaces, and synchronize concurrent readers/writers via `seqlock_t`.
- Risks: the data structure is bounded to one page and uses packed sector-based arithmetic; callers must respect `shift`, `sector`, and `size` semantics. `devm_exit_badblocks()` warns if the instance is not associated with the device that initialized it.
- Study notes: the macros explain the on-page format better than the struct does. The `unacked_exist` flag is only probabilistic until a read scan confirms none remain.

## `sources/bpf-next/include/linux/balloon.h`
- Purpose: common interface for memory balloon drivers, including movable-page migration support.
- Important symbols: `struct balloon_dev_info` tracks inflated pages, isolated-page count, migration callback, and whether managed page counts should be adjusted; helpers for page alloc/enqueue/dequeue and list enqueue/dequeue; `balloon_devinfo_init`.
- Dependencies: page/migration/GFP/list infrastructure.
- Integration role: virtualization balloon drivers use this shared framework so ballooned pages can participate in the kernel movable-page migration path.
- Risks: the file-level comment is the critical contract: `page->private` and balloon list membership must be manipulated under `balloon_pages_lock` to avoid races with compaction/isolation. Violating that makes migration unsafe.
- Study notes: this header is more about invariants than API surface. The two rules in the comment are the real design center.

## `sources/bpf-next/include/linux/base64.h`
- Purpose: small kernel base64 encode/decode API with variant selection.
- Important symbols: `enum base64_variant` supports standard RFC 4648, URL-safe RFC 4648, and IMAP RFC 3501 alphabets; `BASE64_CHARS(nbytes)` estimates encoded length; `base64_encode`/`base64_decode` accept a `padding` flag.
- Dependencies: only `linux/types.h`; implementation is elsewhere.
- Integration role: shared utility for kernel subsystems that need textual binary encoding with selectable alphabet/padding behavior.
- Risks: callers must size buffers correctly and keep encode/decode variant and padding settings consistent; the length macro rounds for encoded size but does not include a trailing NUL.
- Study notes: notable because it generalizes the earlier single-alphabet helper into variant-aware APIs.

## `sources/bpf-next/include/linux/bcd.h`
- Purpose: BCD↔binary conversion helpers with constant-folding fast paths.
- Important symbols: macros `bcd2bin`, `bin2bcd`, `bcd_is_valid`; compile-time forms `const_bcd2bin`, `const_bin2bcd`, `const_bcd_is_valid`; runtime functions `_bcd2bin` and `_bin2bcd`.
- Dependencies: `linux/compiler.h` for `__builtin_constant_p` and const attributes.
- Integration role: used by RTC and firmware-oriented code dealing with BCD register formats.
- Risks: conversions operate on byte-sized BCD assumptions; invalid BCD input is only detectable if the caller explicitly uses `bcd_is_valid`.
- Study notes: the design optimizes constant expressions aggressively, so many call sites compile to pure arithmetic without function calls.

## `sources/bpf-next/include/linux/bch.h`
- Purpose: public API and control structure for the generic BCH ECC library.
- Important symbols: `struct bch_control` stores field parameters (`m`, `t`, `n`, `ecc_bits`, `ecc_bytes`) and all lookup/work buffers; APIs are `bch_init`, `bch_free`, `bch_encode`, `bch_decode`.
- Dependencies: `linux/types.h`; internal type `struct gf_poly` is opaque from this header.
- Integration role: NAND/flash/storage code can instantiate runtime-configurable BCH codecs rather than baking a fixed polynomial/code layout.
- Risks: memory footprint and lifetime are nontrivial because `bch_control` owns many dynamically allocated tables/buffers. Callers must keep `swap_bits`, primitive polynomial choice, and data/ecc layout consistent across encode/decode.
- Study notes: `ecc_bits` versus `ecc_bytes` is the first thing to track; it signals exact generator degree versus allocated storage.

## `sources/bpf-next/include/linux/bcm47xx_nvram.h`
- Purpose: Broadcom BCM47xx NVRAM access API with config-gated stubs.
- Important symbols: init-from-I/O-memory or raw memory routines, getenv lookup, GPIO-pin lookup, full-contents extraction and release helper.
- Dependencies: errno/types/vmalloc.
- Integration role: platform code and board-support drivers use it to obtain persisted board/configuration parameters from BCM47xx NVRAM.
- Risks: when `CONFIG_BCM47XX_NVRAM` is off, the API mostly degrades to `-ENOTSUPP` or `NULL`, so callers must handle that path. Ownership of full contents is explicit: release with `bcm47xx_nvram_release_contents()` which `vfree`s.
- Study notes: this is an interface header only; the notable design choice is the stubbed-out compatibility surface rather than `#ifdef` at call sites.

## `sources/bpf-next/include/linux/bcm47xx_sprom.h`
- Purpose: BCM47xx SPROM helper API with optional fallback registration.
- Important symbols: `bcm47xx_fill_sprom()` populates an `ssb_sprom`; `bcm47xx_sprom_register_fallbacks()` installs fallback handlers; config-disabled stubs no-op or return `-ENOTSUPP`.
- Dependencies: Broadcom SSB SPROM type is forward-declared.
- Integration role: board/platform code can synthesize SPROM data for devices when direct hardware SPROM access is absent or incomplete.
- Risks: because the stub path silently does nothing for `fill_sprom`, consumers must know whether they require actual population or are tolerant of empty defaults.
- Study notes: the `prefix` and `fallback` arguments suggest NVRAM-derived or board-specific keyed population, but behavior is not visible here.

## `sources/bpf-next/include/linux/bcm47xx_wdt.h`
- Purpose: shared watchdog descriptor for BCM47xx watchdog drivers.
- Important symbols: `struct bcm47xx_wdt` embeds function pointers for timer programming in ticks and milliseconds, max timeout, opaque `driver_data`, embedded `watchdog_device`, and a software timer/tick counter; helper `bcm47xx_wdt_get_drvdata`.
- Dependencies: timer API, watchdog core, atomics.
- Integration role: platform watchdog implementations can share a common shape for hardware-specific operations while exposing the standard watchdog device.
- Risks: the interface expects both hard timer programming and soft fallback timer behavior to coexist; correctness depends on consistent use of `soft_timer` and `soft_ticks` in implementation.
- Study notes: mostly a struct contract; the embedded `watchdog_device` makes this a bridge between platform-specific hardware control and the generic watchdog subsystem.

## `sources/bpf-next/include/linux/bcm963xx_nvram.h`
- Purpose: definition and validation helper for Broadcom BCM963xx board NVRAM format.
- Important symbols: size constants `BCM963XX_NVRAM_V4_SIZE`/`V5_SIZE`, NAND partition enum, `struct bcm963xx_nvram`, accessors `bcm963xx_nvram_nand_part_offset/size`, and inline checksum verifier `bcm963xx_nvram_checksum()`.
- Dependencies: CRC32, Ethernet address constants, size helpers.
- Integration role: boot/platform code can parse board identity, MAC base/count, PSI size, and NAND partition layout from flash NVRAM.
- Risks: the header explicitly warns not to use `sizeof(struct bcm963xx_nvram)` as a minimum required layout because the struct is versioned and may grow. Checksum calculation depends on version-specific length and zeroing the checksum field position.
- Study notes: partition offsets/sizes are expressed in KiB units and converted to bytes by helpers; version `<=4` selects the shorter checksum domain.

## `sources/bpf-next/include/linux/bcm963xx_tag.h`
- Purpose: packed description of Broadcom firmware image tag/header format used by BCM963xx-class images.
- Important symbols: fixed string-length macros, Pirelli-related constants, `BCM963XX_EXTENDED_SIZE`, and `struct bcm_tag` containing textual numeric fields plus multiple CRC32s.
- Dependencies: only `linux/types.h`.
- Integration role: firmware image tooling, parsers, or flash-upgrade code can read/write vendor image headers compatible with Broadcom boot/upgrade expectations.
- Risks: fields are ASCII byte arrays for numeric values, not native integers, except CRC members. The comments show firmware assumptions around rootfs/kernel layout and flashing length; consumers that reinterpret these fields naively may generate unusable images.
- Study notes: the tag is layout-driven. Every offset comment matters for compatibility, and the “kernel first vs rootfs first” note explains why address/length semantics are unintuitive.

## `sources/bpf-next/include/linux/bcma/bcma.h`
- Purpose: primary public header for the Broadcom AMBA (BCMA) bus subsystem.
- Important symbols: bus/core identity enums and IDs, `struct bcma_device`, `struct bcma_bus`, `struct bcma_driver`, `struct bcma_host_ops`, driver registration macros, inline MMIO accessors, helper bitmask setters, DMA translation constants, and host-PCI hooks.
- Dependencies: PCI core, mod_devicetable, BCMA sub-driver headers, SSB SPROM sharing, BCMA register definitions.
- Integration role: this is the central object model for discovering BCMA cores, binding per-core drivers, accessing registers, and exposing chip/board/SPROM metadata to child drivers.
- Risks: this is heavily configuration-sensitive. Many fields and helpers only make sense for specific host types or optional features (`CONFIG_BCMA_BLOCKIO`, PCI host support). `bcma_mask32`/`set32` style helpers are read-modify-write and assume safe register semantics.
- Study notes: start from `struct bcma_bus`: it aggregates all core drivers (`drv_cc`, `drv_pci`, `drv_pcie2`, `drv_mips`, `drv_gmac_cmn`) and shows BCMA’s “one bus object, many logical cores” architecture.

## `sources/bpf-next/include/linux/bcma/bcma_driver_arm_c9.h`
- Purpose: register definitions for the BCMA ARM Cortex-A9 DMU/CRU block.
- Important symbols: USB2 PLL control register/bitfields, clockset key, straps control, and strap bits for USB3 and 4-byte mode.
- Dependencies: none beyond inclusion.
- Integration role: consumed by BCMA SoC support or low-level init code targeting ARM CA9-based Broadcom SoCs.
- Risks: pure register-definition header; correctness depends entirely on matching the intended core revision/SoC.
- Study notes: very narrow scope compared with other BCMA headers; this is a per-core register slice, not a driver API.

## `sources/bpf-next/include/linux/bcma/bcma_driver_chipcommon.h`
- Purpose: register map, feature flags, per-core state structs, and helper APIs for the BCMA ChipCommon core and PMU.
- Important symbols: the large `BCMA_CC_*` register/bitfield namespace; `struct bcma_chipcommon_pmu`, optional flash descriptors (`bcma_pflash`, `bcma_sflash`, `bcma_nflash`), serial-port description, `struct bcma_drv_cc`, `struct bcma_drv_cc_b`, and helper macros/functions for register access, GPIO, watchdog, PLL, PMU, chipctl, and MII access.
- Dependencies: platform device, NAND platform data, GPIO framework, optional BCMA config symbols.
- Integration role: ChipCommon is the SoC housekeeping core: clocks, PMU, flash, GPIO, watchdog, OTP/SPROM, UARTs. BCMA bus setup and multiple child drivers depend on this header’s definitions.
- Risks: this is highly hardware-revision-specific. The register namespace mixes generic and chip-specific semantics, often annotated by core revision. Incorrect feature detection or register use across revisions would be dangerous. Optional embedded structs change with config and can affect consumers’ assumptions.
- Study notes: separate the concerns mentally: ChipCommon core registers, PMU registers, flash/NAND interfaces, GPIO/watchdog helpers, and chip-specific chipctl bits. The comments around rev constraints are essential.

## `sources/bpf-next/include/linux/bcma/bcma_driver_gmac_cmn.h`
- Purpose: register definitions and minimal state for the BCMA GMAC common core.
- Important symbols: PHY access/PHY control register definitions, CFP/TCAM/UDF register ranges, `struct bcma_drv_gmac_cmn` with `phy_mutex`, and thin register-access macros.
- Dependencies: `linux/types.h`; expects BCMA core accessors from the surrounding BCMA headers.
- Integration role: shared low-level support for Ethernet MAC/PHY configuration across Broadcom SoCs that expose a GMAC common block on BCMA.
- Risks: the comment on `phy_mutex` is the critical usage rule: accesses to `BCMA_GMAC_CMN_PHY_ACCESS` and `_PHY_CTL` must be serialized.
- Study notes: mostly register constants. The `phy_mutex` indicates concurrency at the PHY management interface is a real concern.

## `sources/bpf-next/include/linux/bcma/bcma_driver_mips.h`
- Purpose: register map and driver state for the BCMA MIPS core.
- Important symbols: interrupt-routing bitfields in `BCMA_MIPS_IPSFLAG`, MIPS 74K core register offsets, OOB select registers, `struct bcma_drv_mips`, and `bcma_cpu_clock()`.
- Dependencies: BCMA device forward declaration.
- Integration role: SoC support and interrupt setup code use this to route BCMA backplane flags onto MIPS interrupt lines and manage the CPU core block.
- Risks: pure hardware mapping; interrupt-routing masks/shifts are easy to misuse.
- Study notes: useful primarily when reading BCMA MIPS setup code; the header itself provides the register vocabulary and minimal state flags.

## `sources/bpf-next/include/linux/bcma/bcma_driver_pci.h`
- Purpose: register definitions and driver state for the original BCMA PCI/PCIe core.
- Important symbols: PCI core register space (`BCMA_CORE_PCI_*`), MDIO/SerDes access bitfields, config-space access macros, hostmode support structs (`bcma_drv_pci_host`), `struct bcma_drv_pci`, power-save hooks, and optional hostmode PCI BIOS/platform helpers.
- Dependencies: PCI types, BCMA bus/core infrastructure, optional hostmode config.
- Integration role: supports both device/client-side and hostmode operation of BCMA PCI/PCIe cores, including config-space access, mailbox interrupts, GPIO, SerDes programming, and SPROM shadow handling.
- Risks: the header mixes legacy PCI and PCIe-specific registers and rev-dependent MDIO encodings. Hostmode support is strongly config-gated. There is a suspicious trailing incomplete macro line `#define BCMA_CORE_PCI_` in the provided text, which would matter if this exact source is compiled as shown.
- Study notes: separate three layers when studying users: backplane↔PCI translation windows, PCIe internal/MDIO diagnostics, and optional host-controller plumbing.

## `sources/bpf-next/include/linux/bcma/bcma_driver_pcie2.h`
- Purpose: register definitions and lightweight state for the BCMA PCIe Gen2 core.
- Important symbols: `BCMA_CORE_PCIE2_*` register map for clock/reset, PM, LTR, interrupts, MSI/EQ windows, inbound/outbound address mapping, SPROM shadow, memory/ECC, and misc status; `struct bcma_drv_pcie2` stores core pointer and negotiated/request size; read/write/set/mask helpers.
- Dependencies: BCMA accessors via included context.
- Integration role: used by Broadcom Gen2 PCIe core support for link/power management, host/device interrupt mapping, MSI routing, and config-space indirect access.
- Risks: dense low-level register surface with many host/device dual-use registers. LTR and mapping registers imply firmware/hardware coordination requirements not visible here.
- Study notes: `reqsize` suggests negotiated PCIe request-size tracking; the register map is broader and more modern than `bcma_driver_pci.h`, especially around MSI and event queues.

## `sources/bpf-next/include/linux/bcma/bcma_regs.h`
- Purpose: BCMA-wide shared register and address-space definitions.
- Important symbols: shared clock-control/status register `BCMA_CLKCTLST`, common agent registers (`BCMA_IOCTL`, `BCMA_IOST`, reset control/status), PCI config-space offsets for BCMA devices, and large SoC physical address-map constants.
- Dependencies: none beyond inclusion.
- Integration role: used across BCMA core drivers when touching registers shared by many core types or when translating between backplane and host-visible address windows.
- Risks: several definitions are chip- or revision-specific despite living in a “shared” header; consumers still need surrounding feature checks.
- Study notes: this is the common vocabulary layer beneath the per-core headers. The address-map section is especially useful when tracing DMA or flash mappings.

## `sources/bpf-next/include/linux/bcma/bcma_soc.h`
- Purpose: thin wrapper for BCMA SoC-host registration.
- Important symbols: `struct bcma_soc` packages a `bcma_bus` with owning `device`; exported init/register helpers `bcma_host_soc_register`, `bcma_host_soc_init`, and generic `bcma_bus_register`.
- Dependencies: `bcma.h`.
- Integration role: platform/arch code for on-SoC BCMA instances uses this to bootstrap a BCMA bus outside PCI/SDIO host modes.
- Risks: minimal API surface; the real behavior lives elsewhere.
- Study notes: conceptually this is the entry point for non-PCI BCMA discovery.

## `sources/bpf-next/include/linux/binfmts.h`
- Purpose: core executable-format loading API and `execve` state container.
- Important symbols: `struct linux_binprm` holds the mutable state of an exec load, including argv/env staging, files, creds, flags, stack limit, and first bytes buffer; `struct linux_binfmt` defines loader and optional coredump callbacks; registration helpers `register_binfmt`/`insert_binfmt`; exec helpers like `begin_new_exec`, `setup_new_exec`, `finalize_exec`, `setup_arg_pages`, `bprm_change_interp`, `kernel_execve`.
- Dependencies: scheduler, unistd, arch exec hooks, UAPI binfmt definitions, and optional `CONFIG_BINFMT_MISC`.
- Integration role: executable loaders (ELF, script, misc, etc.) plug into this interface, while the exec core passes around `linux_binprm` through credential, interpreter, and memory-setup stages.
- Risks: `linux_binprm` contains multiple privilege and point-of-no-return flags that govern security-sensitive transitions. Callers/loaders must respect `secureexec`, `unsafe`, `per_clear`, and arg-staging semantics. MMU vs !MMU layout differs materially.
- Study notes: the comments on `point_of_no_return`, `secureexec`, and `interp`/`filename` split are central for understanding exec-flow correctness and observable process identity.

## `sources/bpf-next/include/linux/bio-integrity.h`
- Purpose: block-layer integrity payload API layered on top of `struct bio`.
- Important symbols: `enum bip_flags`; `struct bio_integrity_payload` with its own iterator and `bio_vec` array; iteration macros; access helpers `bio_integrity`, `bio_integrity_flagged`, seed accessors, alloc/map/add/clone/advance/trim routines, and filesystem-facing helpers `fs_bio_integrity_*`.
- Dependencies: `bio.h`, and extensive config gating on `CONFIG_BLK_DEV_INTEGRITY`.
- Integration role: enables per-bio metadata such as protection information / integrity tags to travel with block I/O, including user mapping and filesystem generation/verification.
- Risks: semantics differ sharply when integrity support is disabled; many helpers become stubs or `-EINVAL`. `bio_integrity()` only returns non-NULL when `REQ_INTEGRITY` is set, so callers must not assume `bi_integrity` alone is authoritative.
- Study notes: study alongside `bio.h`; the separate `bip_iter`/`bip_vec` model mirrors normal bio payload iteration, which helps explain cloning and advancement behavior.

## `sources/bpf-next/include/linux/bio.h`
- Purpose: central block-I/O vector API for `struct bio` creation, iteration, splitting, chaining, completion, and buffer/page association.
- Important symbols: iterator macros (`bio_for_each_segment`, `bio_for_each_bvec`, `bio_for_each_segment_all`, folio iterators), state helpers (`bio_has_data`, `bio_data_dir`, `bio_advance`, `bio_segments`), allocation/lifecycle (`bio_alloc*`, `bio_init*`, `bio_put`, `bio_reset`, `bio_reuse`), page/folio addition, submission/completion (`submit_bio`, `bio_endio`), list utilities (`struct bio_list`), bioset infrastructure, and blkcg hooks.
- Dependencies: mempool, block types, uio, page/folio helpers, request-queue limits, optional cgroup and zoned block support.
- Integration role: this is one of the core block-layer headers. Filesystems, block drivers, DM/MD/remappers, and integrity code all build on these abstractions.
- Risks: heavy semantic overloading by op type. Discard/secure erase/write zeroes intentionally do not advance iterators like data I/O. Reference counting and chaining are subtle (`BIO_REFFED`, `BIO_CHAIN`, `__bi_cnt`, `__bi_remaining`). Cloned bios and all-segment iteration have explicit caveats.
- Study notes: understand three layers: iterator semantics, memory ownership/lifetime, and stacking/remapping support. The inline helpers encode many invariants that higher-level code relies on.

## `sources/bpf-next/include/linux/bit_spinlock.h`
- Purpose: compact bit-based spinlock primitives for locking one bit inside a word.
- Important symbols: `bit_spin_lock`, `bit_spin_trylock`, `bit_spin_unlock`, `__bit_spin_unlock`, `bit_spin_is_locked`, plus the `__bitlock(bitnum, addr)` fake lockdep/static-analysis token machinery.
- Dependencies: preemption control, atomic bitops, BUG/WARN infrastructure, `cpu_relax()`.
- Integration role: specialized low-overhead locking when a full `spinlock_t` is too large or the lock must share storage with other flags.
- Risks: the header itself says ordinary spinlocks are significantly faster; this is for niche cases. Correctness depends on preemption disable/enable pairing and on using atomic or non-atomic unlock variants appropriately.
- Study notes: the fake context type is there for static lock analysis, not runtime behavior. Also note that on non-SMP/non-debug builds, lock state checks degenerate substantially.

## `sources/bpf-next/include/linux/bitfield.h`
- Purpose: compile-time checked bitfield packing/extraction helpers, plus endian-aware field encoder/decoder helpers.
- Important symbols: `FIELD_MAX`, `FIELD_FIT`, `FIELD_PREP`, `FIELD_PREP_CONST`, `FIELD_GET`, `FIELD_MODIFY`, lower-case runtime-mask variants `field_prep`/`field_get`, and generated helpers like `u32_encode_bits`, `le32_get_bits`, etc.
- Dependencies: build-bug helpers, type checking, byteorder helpers.
- Integration role: ubiquitous register-field manipulation header used across drivers and core code to avoid hand-rolled shifts/masks.
- Risks: masks must be contiguous and usually compile-time constants for the uppercase API. The macros intentionally fail compilation for zero masks, non-contiguous masks, or oversized constant values. Lower-case variants relax const-ness but lose some static guarantees.
- Study notes: the distinction between shifted field masks and unshifted values is the core mental model. The header is designed to make misuse a compile-time error wherever possible.

## `sources/bpf-next/include/linux/bitmap-str.h`
- Purpose: string parsing/formatting API for kernel bitmaps.
- Important symbols: parse helpers from kernel and user buffers (`bitmap_parse*`, `bitmap_parselist*`), and formatting helpers for full bitmask or list output (`bitmap_print_to_pagebuf`, `bitmap_print_bitmask_to_buf`, `bitmap_print_list_to_buf`).
- Dependencies: only basic types plus `__user` annotations through included headers elsewhere.
- Integration role: used by procfs/sysfs/debugfs-style interfaces that expose or accept CPU masks, IRQ affinities, and similar bitmap-backed configuration.
- Risks: callers must provide correct `nbits`/`nmaskbits` and buffer windowing (`off`, `count`) semantics; user and kernel parsers are separate to preserve access rules.
- Study notes: thin declaration header, but important for text ABI surfaces because list format and raw bitmask format are both supported.
