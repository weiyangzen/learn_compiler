## `sources/bpf-next/include/linux/mmzone.h`
- Core VM zoning header for the buddy allocator, LRU/reclaim, NUMA accounting, sparsemem, memory hotplug, and page-flag layout. It defines the public shape of `zone`, `pglist_data`, `lruvec`, `free_area`, per-CPU page caches, zonelists, and sparse memory metadata.
- Important configuration pivots: `MAX_PAGE_ORDER`, `PAGE_BLOCK_MAX_ORDER`, `MAX_FOLIO_ORDER`, `CONFIG_LRU_GEN`, `CONFIG_NUMA`, `CONFIG_SPARSEMEM`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_CMA`, `CONFIG_ZONE_DEVICE`, `CONFIG_TRANSPARENT_HUGEPAGE`. Many enums here are ABI-like for `/proc/vmstat` and flag packing.
- Integration role: allocator/reclaim code in `mm/` depends on these layouts and helper inlines (`zone_managed_pages()`, `page_zonenum()`, zonelist iterators, `pfn_valid()`, watermark helpers). Page-flag bit offsets (`ZONES_PGOFF`, `LRU_GEN_PGOFF`, etc.) tie directly to `struct page`/`folio` encoding.
- Risks/study notes: heavy “must stay in sync” contracts with other MM code; many fields have strict locking/RCU rules documented inline. Sparsemem and LRU-gen sections are especially easy to break because they mix config-dependent layout, bit-packing, and hotplug/RCU semantics.

## `sources/bpf-next/include/linux/mnt_idmapping.h`
- Defines mount-idmapped UID/GID abstractions `vfsuid_t` and `vfsgid_t`, plus conversion helpers between VFS-visible ids, kernel ids, and filesystem user namespaces.
- Important symbols: sentinel mappings `nop_mnt_idmap` and `invalid_mnt_idmap`, constructors `VFSUIDT_INIT`/`VFSGIDT_INIT`, conversions `make_vfsuid()`, `from_vfsuid()`, `mapped_fsuid()`, and validity/equality helpers.
- Dependencies are explicit on `uidgid.h`, `struct mnt_idmap`, and `struct user_namespace`; callers are VFS/filesystems that need correct id translation at mount boundaries.
- Risks/study notes: this API is intentionally type-separating so code does not mix raw `uid_t`/`gid_t` with mapped kernel ids. Invalid mappings deliberately propagate as `-1`; review all call sites for “has mapping” checks before committing ids to inode metadata.

## `sources/bpf-next/include/linux/mnt_namespace.h`
- Minimal mount-namespace API surface: namespace cloning, refcount release, conversion to `ns_common`, and exported `/proc/*mount*` file operations.
- Important symbols: `copy_mnt_ns()`, `put_mnt_ns()`, `from_mnt_ns()`, `init_mnt_ns`, and `DEFINE_FREE(put_mnt_ns, ...)` for scoped cleanup.
- Integration role: namespace management code and procfs mount views include this rather than the full internal namespace implementation.
- Risks/study notes: almost all behavior is opaque here; lifetime is the main contract. `IS_ERR_OR_NULL` handling in the cleanup macro suggests callers may receive ERR_PTR namespaces.

## `sources/bpf-next/include/linux/mod_devicetable.h`
- Canonical definition of device-ID table structs emitted into modules for userspace alias generation and in-kernel matching. Covers a very large set of buses/subsystems: PCI, USB, HID, ACPI, OF, I2C, SPI, MDIO, platform, MHI, DFL, and many more.
- Important contract: the opening comment requires `scripts/mod/file2alias.c` to stay in sync. Struct field layout is effectively tooling ABI for module alias extraction.
- Integration role: drivers declare `MODULE_DEVICE_TABLE()` data with these structs; build scripts and bus matchers consume them. `kernel_ulong_t` is used repeatedly as driver-private payload storage.
- Risks/study notes: this file is high-risk for silent tooling breakage because many structs are parsed outside the C type system. Layout-sensitive attributes like `packed`, explicit fixed-size strings, and modalias format macros matter.

## `sources/bpf-next/include/linux/module.h`
- Primary kernel module header: declares module metadata macros, module lifecycle entrypoints, symbol lookup/refcount APIs, per-module memory layout, sysfs representation, kallsyms hooks, and the central `struct module`.
- Important symbols/config: `module_init()`, `module_exit()`, `MODULE_*` metadata macros, `MODULE_DEVICE_TABLE()`, `struct module`, `enum module_state`, `enum mod_mem_type`, `try_module_get()`/`module_put()`, `symbol_get()`/`symbol_put()`. Large parts are gated by `CONFIG_MODULES`, `CONFIG_SYSFS`, `CONFIG_KALLSYMS`, `CONFIG_MODULE_UNLOAD`, `CONFIG_LIVEPATCH`.
- Integration role: nearly every loadable driver includes this; module loader, sysfs, kallsyms, livepatch, BPF/raw events, tracing, KUnit, and architecture-specific module code all hang off `struct module`.
- Risks/study notes: this is both source API and deep internal ABI. Refcount/lifetime rules around `try_module_get()`, section layout classification, and config-dependent `struct module` members are critical; many helpers intentionally degrade to stubs when modules are disabled.

## `sources/bpf-next/include/linux/module_signature.h`
- Tiny interface for module signature verification, wrapping the UAPI signature struct and exporting `mod_check_sig()`.
- Important symbols: `struct module_signature` from `uapi/linux/module_signature.h` and `mod_check_sig(const struct module_signature *ms, size_t file_len, const char *name)`.
- Integration role: module loader signature enforcement path uses this to validate trailing signature metadata on module files.
- Risks/study notes: despite its size, it sits on a trust boundary. Length handling and the exact UAPI structure shape are the key study points.

## `sources/bpf-next/include/linux/module_symbol.h`
- Small helper header for module symbol processing.
- Important symbols: `enum ksym_flags` currently only exposes `KSYM_FLAG_GPL_ONLY`; `is_mapping_symbol()` filters ELF mapping/local symbols such as `.L*`, `L0*`, and `$*`.
- Integration role: module/kallsyms code can ignore non-real symbols when walking/exporting symbol tables.
- Risks/study notes: symbol-name heuristics are architecture/toolchain sensitive; changing this can affect exported symbol visibility or alias processing.

## `sources/bpf-next/include/linux/moduleloader.h`
- Architecture hook layer for the generic module loader. Defines relocation, section classification, finalization, and cleanup interfaces that `kernel/module.c` and arch code share.
- Important symbols: `module_elf_check_arch()`, `module_frob_arch_sections()`, `apply_relocate()`/`apply_relocate_add()`, `module_finalize()`, `module_arch_cleanup()`, `module_init_section()`, `module_exit_section()`.
- Integration role: bridges generic ELF/module loading with arch-specific relocation formats and section handling; livepatch gets an extra `clear_relocate_add()` hook.
- Risks/study notes: at least one relocation path must exist per architecture. The fallback stubs return `-ENOEXEC` and log “REL relocation unsupported”, so config/arch mismatches fail late at load time.

## `sources/bpf-next/include/linux/moduleparam.h`
- Defines the kernel/module parameter system: metadata emission, parameter registration, sysfs exposure, type checking, parser ops, and standard parameter types.
- Important symbols: `MODULE_INFO`, `module_param*` macro family, `struct kernel_param`, `struct kernel_param_ops`, `parse_args()`, `param_ops_*`, `module_param_array*`, `module_param_string`, `module_param_hw*`.
- Integration role: built-in kernel command-line parameters and loadable module parameters both compile down through this interface into `__param` and `.modinfo` sections.
- Risks/study notes: this file mixes compile-time metaprogramming with runtime parsing. Permission verification, unsafe/hardware parameter flags, and locking around mutable parameter storage (`kernel_param_lock()`) are the main correctness points.

## `sources/bpf-next/include/linux/most.h`
- Public API for MOST core, adapter drivers (HDMs), and components (AIMs). Models channel capabilities/configuration, buffer objects (`mbo`), interfaces, and pluggable components.
- Important symbols: `struct most_interface`, `struct most_component`, `struct mbo`, `struct most_channel_capability`, `struct most_channel_config`, plus registration/control APIs like `most_register_interface()`, `most_register_component()`, `most_start_channel()`.
- Integration role: MostCore owns MBO lifecycle and routing between interface drivers and higher-level components; sysfs/configfs hooks are exposed through the API.
- Risks/study notes: ownership rules around `mbo` are the key contract and are documented in detail. Unreturned MBOs on unload/deregister are explicitly called out as leak-prone.

## `sources/bpf-next/include/linux/mount.h`
- Core VFS mount interface describing `struct vfsmount`, mount flags, write-access helpers, mount creation helpers, and unmount/expiry utilities.
- Important symbols: `enum mount_flags`, `struct vfsmount`, `mnt_idmap()`, `mnt_want_write()`/`mnt_drop_write()`, `fc_mount()`, `vfs_kern_mount()`, `kern_mount()`, `kern_unmount()`, `do_mount()`.
- Integration role: filesystems, VFS mount code, and in-kernel pseudo-filesystem users depend on this rather than mount-internal structures.
- Risks/study notes: `mnt_idmap()` uses `READ_ONCE()` and documents pairing with `smp_store_release()` in idmapped mount setup, so there is an explicit memory-ordering contract. Flag sets mix user-visible policy bits and internal lifecycle bits.

## `sources/bpf-next/include/linux/moxtet.h`
- Bus/driver API for the Turris MOX module configuration bus.
- Important symbols: module IDs (`enum turris_mox_module_id`), controller state `struct moxtet`, driver wrapper `struct moxtet_driver`, child device `struct moxtet_device`, and registration macros like `module_moxtet_driver`.
- Integration role: provides a small custom bus with IRQ-domain support, per-module devices, and read/write helpers for module communication.
- Risks/study notes: device/module topology is fixed-size (`TURRIS_MOX_MAX_MODULES`, `MOXTET_NIRQS`), so bounds and mapping logic matter. IRQ masking/existence bookkeeping sits inside the controller struct, implying bus-specific interrupt routing complexity.

## `sources/bpf-next/include/linux/mpage.h`
- Block-only helper declarations for multipage read/writeback of page-cache folios.
- Important symbols: `mpage_readahead()`, `mpage_read_folio()`, `__mpage_writepages()`, and the thin wrapper `mpage_writepages()`.
- Integration role: classic block-backed filesystems can reuse these helpers around a `get_block_t` mapper instead of writing their own BIO assembly.
- Risks/study notes: the header is intentionally unusual: no normal include guard, only `#ifdef CONFIG_BLOCK`, and a comment warns callers to “get it right” in `.c` files. It is a narrow helper API, not a subsystem definition.

## `sources/bpf-next/include/linux/mpi.h`
- Kernel multi-precision integer API derived from GnuPG/GMP-style code, used for cryptographic big-number arithmetic and serialization.
- Important symbols: opaque-ish `MPI` (`struct gcry_mpi *`), limb sizing macros, allocation/copy APIs, raw/scatterlist encoding APIs, and arithmetic helpers like `mpi_powm()`, `mpi_mod()`, `mpi_mulm()`.
- Integration role: crypto and key-handling code can operate on large integers without embedding a separate bignum implementation.
- Risks/study notes: the struct exposes allocation flags and limb pointers, so callers can misuse internals if they bypass helpers. Size/bit-count metadata (`alloced`, `nlimbs`, `nbits`) must stay coherent for serialization and arithmetic.

## `sources/bpf-next/include/linux/mpls.h`
- Small MPLS helper header deriving host-usable masks from UAPI label-stack-field definitions.
- Important symbols: `MPLS_TTL_MASK`, `MPLS_BOS_MASK`, `MPLS_TC_MASK`, `MPLS_LABEL_MASK`.
- Integration role: kernel MPLS code can manipulate the logical field values without repeating shifts from `uapi/linux/mpls.h`.
- Risks/study notes: purely macro-level; correctness depends on the paired UAPI shift/mask definitions.

## `sources/bpf-next/include/linux/mpls_iptunnel.h`
- Thin wrapper exposing the MPLS IP-tunnel UAPI definitions to in-kernel users.
- Important symbols: only the include of `uapi/linux/mpls_iptunnel.h`.
- Integration role: keeps kernel users on the same structure/constant definitions used by netlink/userspace.
- Risks/study notes: essentially ABI forwarding; any layout change is UAPI-sensitive.

## `sources/bpf-next/include/linux/mroute.h`
- IPv4 multicast-routing interface: socket option entrypoints, ioctl hooks, route lookup, config-dependent stubs, and the IPv4-specific `mfc_cache` wrapper around common multicast forwarding state.
- Important symbols: `ip_mroute_setsockopt()`, `ipmr_ioctl()`, `ipmr_get_route()`, `struct mfc_cache`, `ipmr_rule_default()`, `VIFF_STATIC`.
- Integration role: IPv4 multicast routing code layers on `mroute_base.h` common types while exposing protocol-specific socket/ioctl interfaces.
- Risks/study notes: heavy `CONFIG_IP_MROUTE` fallback behavior means callers must tolerate `-ENOPROTOOPT`/`-ENOIOCTLCMD` stubs. `mfc_cache` depends on `_c` being first for casting to `struct mr_mfc`.

## `sources/bpf-next/include/linux/mroute6.h`
- IPv6 multicast-routing companion to `mroute.h`, with IPv6 socket/ioctl hooks, route lookup, and `mfc6_cache`.
- Important symbols: `ip6_mroute_setsockopt()`, `ip6_mr_input()`, `ip6_mr_output()`, `ip6mr_get_route()`, `mroute6_is_socket()`, `ip6mr_sk_ioctl()`, `struct mfc6_cache`.
- Integration role: IPv6 multicast stack uses common `mr_mfc` state from `mroute_base.h` while adding IPv6 address keys and socket-specific helpers.
- Risks/study notes: ioctl helper explicitly stages typed userspace buffers for two commands before calling the generic handler. As with IPv4, config stubs silently redirect/disable behavior, e.g. fallback to `ip6_output()` when multicast routing is off.

## `sources/bpf-next/include/linux/mroute_base.h`
- Shared multicast-routing core types for IPv4/IPv6: virtual interfaces, multicast forwarding cache (`mr_mfc`), notifier payloads, tables, common allocation/iteration helpers, and procfs iteration support.
- Important symbols: `struct vif_device`, `struct mr_mfc`, `struct mr_table`, `struct mr_table_ops`, notifier helpers `mr_call_*`, cache refcount helpers `mr_cache_hold()`/`mr_cache_put()`, and iterator helpers for `/proc`.
- Integration role: centralizes the common storage and notifier API so `mroute.h` and `mroute6.h` only add protocol-specific keys and control paths.
- Risks/study notes: concurrency is nontrivial: RCU, refcounts, spinlocks, timers, and notifier sequencing are all visible here. The unresolved/resolved union inside `mr_mfc` is a notable lifecycle split.

## `sources/bpf-next/include/linux/msdos_fs.h`
- Minimal FAT/MS-DOS filesystem helper wrapper around UAPI definitions.
- Important symbol: `fat_valid_media(u8 media)` accepts `0xf0` and all values `>= 0xf8`.
- Integration role: callers can validate the media descriptor byte from boot sectors using a shared inline.
- Risks/study notes: tiny but protocol-specific; valid-media rules are encoded directly, so format compatibility depends on this exact predicate.

## `sources/bpf-next/include/linux/msdos_partition.h`
- Defines legacy MBR partition-table entry layout and selected partition type constants.
- Important symbols: `MSDOS_LABEL_MAGIC`, packed `struct msdos_partition`, and `enum msdos_sys_ind` including extended, Linux, RAID, BSD, Solaris, and DDO-related partition IDs.
- Integration role: partition parsers and block-layer code need the exact packed on-disk layout.
- Risks/study notes: structure packing and little-endian fields are ABI-critical. The enum is descriptive rather than exhaustive; callers should not assume all partition IDs are represented.

## `sources/bpf-next/include/linux/msg.h`
- Internal SysV message-queue message object definition.
- Important symbols: `struct msg_msg` with list linkage, message type/size, segment chaining via `struct msg_msgseg *next`, and LSM/security pointer.
- Integration role: message queue implementation stores each queued message as one of these, with payload immediately following the header.
- Risks/study notes: the flexible “message follows immediately” layout means allocation and bounds handling live elsewhere but are security-sensitive. Chaining through `msg_msgseg` implies large messages may span segments.

## `sources/bpf-next/include/linux/msi.h`
- Main internal MSI/MSI-X framework header for interrupt core, PCI MSI core, MSI domains, and low-level users. It defines MSI message format, descriptors, per-device MSI domain state, iteration APIs, PCI-specific MSI metadata, and generic MSI-domain infrastructure.
- Important symbols/config: `struct msi_msg`, `struct msi_desc`, `struct pci_msi_desc`, `msi_for_each_desc`, `msi_msg_set_addr()`, descriptor insertion/free APIs, generic domain types (`struct msi_domain_ops`, `struct msi_domain_info`, `struct msi_parent_ops`), plus many `CONFIG_GENERIC_MSI_IRQ` / `CONFIG_PCI_MSI` branches.
- Integration role: this is the internal object model connecting devices, irqdomains, MSI table indices, cached messages, PCI/MSI-X quirks, IOMMU MSI remapping, sysfs, and parent interrupt controllers.
- Risks/study notes: descriptor lifetime and locking are central; comments explicitly warn regular drivers away from storing `msi_desc *`. The API surface is highly config-sensitive and mixes software indices, hardware table slots, and domain-local cookies.

## `sources/bpf-next/include/linux/msi_api.h`
- Driver-facing minimal MSI lookup API, separated from the heavier internal MSI core.
- Important symbols: domain IDs (`MSI_DEFAULT_DOMAIN`), `union msi_instance_cookie`, `struct msi_map`, `MSI_ANY_INDEX`, `msi_domain_get_virq()`, and wrapper `msi_get_virq()`.
- Integration role: lets drivers query Linux IRQ numbers by MSI index without depending on `struct msi_desc` internals.
- Risks/study notes: the split from `msi.h` is intentional API hygiene. `struct msi_map.index` doubles as either a valid index or negative error code, so callers must not treat it as unsigned blindly.

## `sources/bpf-next/include/linux/mtd/bbm.h`
- NAND/OneNAND bad-block-management definitions, especially flash bad-block-table (BBT) descriptors and generic BBM bookkeeping.
- Important symbols: `struct nand_bbt_descr`, `struct bbm_info`, option flags like `NAND_BBT_USE_FLASH`, `NAND_BBT_CREATE`, `NAND_BBT_NO_OOB`, `NAND_BBT_DYNAMICSTRUCT`, and `onenand_default_bbt()`.
- Integration role: NAND drivers and generic MTD code use these descriptors to locate, create, persist, and interpret bad-block tables.
- Risks/study notes: many flags alter on-flash format and OOB usage, so incompatible combinations can corrupt discoverability. Multi-chip support is fixed at `NAND_MAX_CHIPS`, and version/pattern offsets are part of the persisted format.

## `sources/bpf-next/include/linux/mtd/blktrans.h`
- Block-translation layer API for exposing MTD devices as block devices.
- Important symbols: `struct mtd_blktrans_dev`, `struct mtd_blktrans_ops`, registration APIs, and `module_mtd_blktrans()` helper. Ops include sector I/O, discard, background work, geometry, flush, open/release, and add/remove hooks.
- Integration role: translators like FTL-like drivers plug into MTD and present a `gendisk`/request-queue backed block interface.
- Risks/study notes: concurrency spans `mutex`, `kref`, request queue state, and optional background processing. `open`/`release` are serialized under the global MTD table mutex, which is a useful assumption for studying lifecycle.

## `sources/bpf-next/include/linux/mtd/cfi.h`
- Major CFI NOR flash header covering query structure layouts, vendor-specific PRI/extended query structs, chip/interleave configuration, command/address helpers, fixup infrastructure, and probe/query helpers.
- Important symbols: `struct cfi_ident`, `struct cfi_private`, vendor IDs/P_IDs, interleave/device-type macros, `cfi_build_cmd_addr()`, `cfi_send_gen_cmd()`, `cfi_qry_present()`, `cfi_read_pri()`, `cfi_fixup()`, `cfi_varsize_frob()`.
- Integration role: CFI probe and command-set drivers parse flash query tables using these exact packed structures and helper conversions, then build `mtd_info` instances.
- Risks/study notes: on-flash structure layout, bank width, interleave, and endianness are all intertwined. The file explicitly warns that without any `CONFIG_MTD_CFI_Ix` interleave selection, no NOR support can function.

## `sources/bpf-next/include/linux/mtd/cfi_endian.h`
- Endianness adaptation macros for CFI flash access.
- Important symbols: `CFI_HOST_ENDIAN`, `CFI_LITTLE_ENDIAN`, `CFI_BIG_ENDIAN`, `CFI_DEFAULT_ENDIAN`, and conversion macros `cpu_to_cfi{16,32,64}` / `cfi{16,32,64}_to_cpu`.
- Integration role: `cfi.h` and map drivers use this to interpret query words and command values correctly across swapped/non-native buses.
- Risks/study notes: config selection is strict; advanced CFI options require exactly one swap mode or emit a preprocessor error. All correctness here is macro-driven, so misuse is compile-time invisible.

## `sources/bpf-next/include/linux/mtd/concat.h`
- API for concatenating multiple MTD devices into a single logical MTD and for managing DT-described “virtual concat” sets.
- Important symbols: `struct mtd_concat`, `mtd_concat_create()` / `mtd_concat_destroy()`, and the `mtd_virt_concat_*` management helpers.
- Integration role: lets higher-level storage stacks treat multiple flash devices/partitions as one continuous address space.
- Risks/study notes: `struct mtd_concat` uses a flexible array of subdevice pointers, so allocation sizing matters. The virtual-concat helpers suggest a multi-stage discovery/add/join lifecycle that can become fragile if component devices appear or disappear dynamically.
