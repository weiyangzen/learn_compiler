## `sources/bpf-next/drivers/rapidio/rio-scan.c`
- Purpose: core RapidIO fabric enumeration/discovery engine. It allocates destination IDs/component tags, walks peer topology recursively, creates `rio_dev`/`rio_net` objects, initializes switch routing, and marks enumeration complete.
- Important symbols: `struct rio_id_table` and `rio_destid_*()` manage per-network destID allocation with a bitmap; `next_destid`/`next_comptag` are file-static global counters reused during a scan; `rio_setup_device()` is the central constructor for `rio_dev`; `rio_enum_peer()` and `rio_disc_peer()` are the recursive topology walkers; `rio_enum_mport()`/`rio_disc_mport()` are the public scan entrypoints.
- Dependencies: relies heavily on low-level maintenance/config access helpers from the RIO core (`rio_mport_read_config_32`, `rio_route_add_entry`, `rio_enable_rx_tx_port`, `rio_mport_get_feature`, `rio_add_device`, `rio_pw_enable`) plus kernel device-model/list/locking APIs.
- Integration role: registered as `rio_scan_ops` through `rio_register_scan()` in `rio_basic_attach()`, optionally auto-started by module parameter `scan`. Switch drivers plug in later through `rdev->rswitch->ops`, and EM init is delegated via `rio_init_em()`.
- Risks: `next_destid` and `next_comptag` are global, not per-network, so concurrent scans or unexpected reentry would be fragile; enumeration error paths partly clear locks but do not obviously unwind partially built device graphs; discovery assumes route tables and component tags are already coherent; recursion depth matches topology depth.
- Study notes: compare enumeration vs discovery paths carefully. Enumeration assigns IDs and clears route tables; discovery trusts existing destIDs/routes and later reconstructs cached `route_table[]` state.

## `sources/bpf-next/drivers/rapidio/rio-sysfs.c`
- Purpose: exports RapidIO devices, networks, and mports into sysfs, including human-readable attributes and a binary maintenance-space `config` file.
- Important symbols: `rio_config_attr()` macro generates simple RO attributes for IDs/revisions; `routes_show`, `lprev_show`, `lnext_show`, and `modalias_show` expose topology and switch routing state; `rio_read_config()`/`rio_write_config()` implement aligned config-space access over the `config` bin attribute; `scan_store()` exposes bus-level rescanning.
- Dependencies: reads fields initialized by scan/core code (`rdev->rswitch->route_table`, `rdev->prev`, `mport->host_deviceid`), uses RapidIO config accessors, sysfs attribute groups, and Linux capability checks (`CAP_SYS_ADMIN`) to gate full maintenance-space reads.
- Integration role: `rio_dev_groups`, `rio_bus_groups`, and `rio_mport_groups` are exported for use by the RapidIO bus/class registration path elsewhere in the subsystem.
- Risks: `routes_show()` and `lnext_show()` assume switch backing data is present; `config` writes expose raw maintenance-space mutation to privileged users; read path avoids undefined config space for non-admins because some hardware hangs on such reads.
- Study notes: `rio_dev_is_attr_visible()` is the switch/non-switch split point. The binary `config` attribute is ABI-relevant because it defines byte ordering and alignment behavior userspace tooling will rely on.

## `sources/bpf-next/drivers/rapidio/rio.c`
- Purpose: RapidIO core services layer. It owns global lists of devices/networks/mports/scanners, registration/lifecycle of nets and devices, routing-table helpers, mailbox/doorbell/port-write resource management, memory mapping wrappers, and scan orchestration.
- Important symbols: global registries `rio_devices`, `rio_nets`, `rio_mports`, `rio_scans`; lifecycle APIs `rio_alloc_net`, `rio_add_net`, `rio_add_device`, `rio_del_device`, `rio_register_mport`, `rio_unregister_mport`; messaging APIs `rio_request_inb_mbox`, `rio_request_outb_mbox`, doorbell and pwrite registration functions; routing APIs `rio_route_add_entry`, `rio_route_get_entry`, `rio_route_clr_table`; topology helpers `rio_get_comptag`, `rio_mport_get_feature`, `rio_mport_get_physefb`; scan control `rio_register_scan`, `rio_mport_scan`, `rio_init_mports`.
- Dependencies: wraps driver-provided `mport->ops` callbacks and optional switch-driver `rio_switch_ops`; uses Linux device/resource/IRQ/DMA/workqueue/list/mutex/spinlock infrastructure.
- Integration role: this is the subsystem hub. `rio-scan.c`, `rio-sysfs.c`, switch drivers, and `rio_cm.c` all build on these exported symbols.
- Risks: many callbacks depend on hardware-specific assumptions, especially outbound message ownership and port-write behavior; global locking is split across mutexes and spinlocks, so list/state consistency matters; `rio_inb_pwrite_handler()` mixes default recovery logic with driver callbacks and route tracing, making failure semantics subtle.
- Study notes: follow three axes separately: object lifecycle, fabric routing, and message/event plumbing. The standard route helpers (`rio_std_route_*`) are the generic fallback when no switch-specific ops are installed.

## `sources/bpf-next/drivers/rapidio/rio.h`
- Purpose: internal RapidIO core header shared by the driver subset here.
- Important symbols: internal prototypes for scan/core helpers, exported sysfs group arrays, and the `RIO_GET_DID`/`RIO_SET_DID` macros that abstract 8-bit vs 16-bit system size encoding.
- Dependencies: includes `<linux/rio.h>` for public RapidIO types and constants; consumed by core, scan, and switch driver sources.
- Integration role: defines the internal contract between `rio.c`, `rio-scan.c`, switch families, and sysfs support.
- Risks: the DID macros are ABI-critical for config-space interpretation; any misuse of `size` changes routing and enumeration behavior across the whole subsystem.
- Study notes: this file is small but semantically important because it identifies which helpers are intended cross-file entrypoints versus private static routines.

## `sources/bpf-next/drivers/rapidio/rio_cm.c`
- Purpose: RapidIO Channelized Messaging driver providing userspace-visible channel semantics over RapidIO mailbox messages through a character device `rio_cm`.
- Important symbols: protocol enums `rio_cm_state`, `rio_cm_pkt_type`, `rio_cm_chop`; wire headers `rio_ch_base_bhdr` and `rio_ch_chan_hdr`; control objects `cm_dev`, `rio_channel`, `cm_peer`, `conn_req`; global channel registry `ch_idr`; core flows `riocm_ch_alloc/create/bind/listen/accept/connect/send/receive/close`; userspace ABI entrypoint `riocm_cdev_ioctl()`.
- Dependencies: depends on RapidIO mailbox APIs from `rio.c`, `rio_mport`/`rio_dev` lifecycle notifications via `class_interface` and `subsys_interface`, Linux `idr`, completions, workqueues, cdev/ioctl, and byte-order helpers (`htonl`, `ntohs` usage implied by included headers).
- Integration role: binds to local mports by reserving one inbound/outbound mailbox (`cmbox` module param), tracks remote message-capable peers discovered on the RapidIO bus, and exposes channel operations to userspace via ioctl-based structs from `linux/rio_cm_cdev.h`.
- Risks: TX path assumes `rio_add_outb_message()` copies buffers immediately; otherwise several `kfree()` sites would be invalid. Channel state changes span IDR locks, channel spinlocks, completions, and peer-removal paths, so teardown races are a major study area. RX userspace copy currently returns `min(msg.size, RIO_MAX_MSG_SIZE)` bytes, not the received header-declared length.
- Study notes: split the code into three layers when reading: wire protocol handling, channel state machine, and userspace cdev ABI. `riocm_remove_dev()` and `riocm_remove_mport()` are the important cleanup paths for race analysis.

## `sources/bpf-next/drivers/rapidio/switches/Kconfig`
- Purpose: Kconfig menu for RapidIO switch-family drivers.
- Important symbols/configuration: `RAPIDIO_CPS_XX`, `RAPIDIO_CPS_GEN2`, and `RAPIDIO_RXS_GEN3` are independent tristate options for Gen1 CPS, Gen2 CPS, and Gen3 RXS IDT switch support.
- Dependencies: selected features map directly to objects in the local `Makefile`; no extra dependency clauses beyond tristate presence are shown here.
- Integration role: controls whether switch-specific `rio_driver` modules are built and thus whether generic routing/EM logic gets overridden by family-specific ops.
- Risks: typo text says `ITD` instead of `IDT` in two help entries; otherwise this is straightforward build-time plumbing.
- Study notes: these options matter because `rio.c` falls back to generic route-table handling when family drivers are absent.

## `sources/bpf-next/drivers/rapidio/switches/Makefile`
- Purpose: build wiring for RapidIO switch support objects.
- Important symbols/configuration: `obj-$(CONFIG_RAPIDIO_CPS_XX) += idtcps.o`, `obj-$(CONFIG_RAPIDIO_CPS_GEN2) += idt_gen2.o`, `obj-$(CONFIG_RAPIDIO_RXS_GEN3) += idt_gen3.o`.
- Dependencies: directly consumes the Kconfig symbols above.
- Integration role: selects which `rio_driver` implementations become available to populate `rdev->rswitch->ops`.
- Risks: none beyond normal config/build mismatches.
- Study notes: useful as the concise map from config symbol to switch implementation file.

## `sources/bpf-next/drivers/rapidio/switches/idt_gen2.c`
- Purpose: device-specific support for IDT CPS Gen2 RapidIO switches, especially routing-table operations, domain access, error-management initialization/handling, and an `errlog` sysfs file.
- Important symbols: route ops `idtg2_route_add_entry/get_entry/clr_table`; domain ops `idtg2_set_domain/get_domain`; EM hooks `idtg2_em_init` and `idtg2_em_handler`; sysfs helper `idtg2_sysfs`; probe/remove install `idtg2_switch_ops` onto `rdev->rswitch`.
- Dependencies: plugged into generic switch abstraction from `rio.c`; uses many family-specific register offsets/macros plus standard RapidIO config accessors.
- Integration role: overrides generic route-table manipulation for Gen2 hardware and adds device-specific EM setup invoked from `rio-scan.c` after enumeration.
- Risks: EM init writes many broadcast/per-port/lane control registers and assumes device model variants by DID; route-table clear logic is Gen2-specific and encodes default/no-route translation conventions (`0xde`/`0xdf`); sysfs `errlog` drains hardware log by repeated reads.
- Study notes: compare its EM responsibilities with the generic port-write recovery in `rio.c`; the split is “device-specific capture/report setup here, common reaction path in core”.

## `sources/bpf-next/drivers/rapidio/switches/idt_gen3.c`
- Purpose: support for IDT RXS Gen3 switches with custom per-port routing-table layout and Gen3-specific hot-swap/error-management behavior.
- Important symbols: route ops `idtg3_route_add_entry/get_entry/clr_table`; EM hooks `idtg3_em_init` and `idtg3_em_handler`; `idtg3_shutdown()` disables repeated PW generation during shutdown; probe installs `idtg3_switch_ops` and disables hierarchical routing when enumerating.
- Dependencies: uses generic `rio_switch_ops` integration, standard config accessors, and Gen3 register map macros for PW, L2 routing, and per-port soft reset.
- Integration role: replaces generic routing with Gen3 table semantics and supplies a hardware-specific error-recovery strategy used by the common port-write path.
- Risks: only 8-bit route destIDs are accepted here; “global table” is emulated by broadcasting to all per-port tables or by reading the ingress-port table, so callers must tolerate that semantic mismatch; hot-swap recovery currently assumes insertion/reset, not full cable flap re-synchronization.
- Study notes: the comments explain an intentional divergence from the generic `rio_clr_err_stopped()` logic. This file is the clearest example of why switch-family ops exist.

## `sources/bpf-next/drivers/rapidio/switches/idtcps.c`
- Purpose: Gen1 IDT CPS switch support with minimal routing and domain operations.
- Important symbols: `idtcps_route_add_entry/get_entry/clr_table`, `idtcps_set_domain/get_domain`, `idtcps_switch_ops`, and probe/remove hooks.
- Dependencies: relies on standard RapidIO routing CSRs and a single vendor register `IDTCPS_RIO_DOMAIN`; no custom EM hooks are provided.
- Integration role: supplies early-generation hardware-specific routing semantics, disables default routing at enumeration time, and sets link timeout value.
- Risks: no EM handling means recovery falls back entirely to generic subsystem behavior; routing clear and add code only handles `RIO_GLOBAL_TABLE`.
- Study notes: this is the simplest switch driver in the set and a good baseline before reading Gen2/Gen3 specializations.

## `sources/bpf-next/drivers/ras/Kconfig`
- Purpose: top-level Kconfig menu for RAS features in this subset.
- Important symbols/configuration: `menuconfig RAS` gates the tree; it sources `arch/x86/ras/Kconfig` and `drivers/ras/amd/atl/Kconfig`; `RAS_FMPM` is a tristate FRU Memory Poison Manager depending on `AMD_ATL && ACPI_APEI`.
- Dependencies: ties generic RAS enablement to the AMD ATL library by dependency and subordinate includes.
- Integration role: ATL becomes a reusable lower layer for FMPM and likely other x86 RAS flows.
- Risks: build/config only; no runtime logic.
- Study notes: useful for seeing ATL’s intended consumers and that ATL is not a standalone feature toggle outside `RAS`.

## `sources/bpf-next/drivers/ras/Makefile`
- Purpose: build manifest for the RAS subtree.
- Important symbols/configuration: `ras.o`, optional `debugfs.o`, `cec.o`, `amd/fmpm.o`, and unconditional descent into `amd/atl/`.
- Dependencies: driven by `CONFIG_RAS`, `CONFIG_DEBUG_FS`, `CONFIG_RAS_CEC`, and `CONFIG_RAS_FMPM`.
- Integration role: ensures ATL sources are built as part of the AMD RAS subtree when selected.
- Risks: none visible.
- Study notes: `obj-y += amd/atl/` means the ATL subdir is always traversed, but actual library linkage still depends on its own config.

## `sources/bpf-next/drivers/ras/amd/atl/Kconfig`
- Purpose: Kconfig for AMD Address Translation Library.
- Important symbols/configuration: `AMD_ATL` is tristate and depends on `AMD_NB`, `X86_64`, `RAS`, `AMD_NODE`, and `MEMORY_FAILURE`; `AMD_ATL_PRM` auto-enables when `AMD_ATL && ACPI_PRMT`.
- Dependencies: tightly scoped to AMD Zen/Data Fabric capable platforms and memory-failure handling.
- Integration role: gates the ATL decoder library and optional PRM-backed path.
- Risks: none at source level; config dependencies make it clear this code is architecture- and feature-specific.
- Study notes: `AMD_ATL_PRM` being `def_bool y` shows PRM support is treated as an add-on capability rather than a separate user choice.

## `sources/bpf-next/drivers/ras/amd/atl/Makefile`
- Purpose: build recipe for the ATL library.
- Important symbols/configuration: aggregates `access.o`, `core.o`, `dehash.o`, `denormalize.o`, `map.o`, `system.o`, `umc.o`, plus optional `prm.o`, into composite object `amd_atl.o`.
- Dependencies: `prm.o` is conditioned on `CONFIG_AMD_ATL_PRM`; final library is emitted by `obj-$(CONFIG_AMD_ATL)`.
- Integration role: shows the library is intentionally decomposed into access/system-discovery/address-transform stages.
- Risks: none visible.
- Study notes: this file is the roadmap for the ATL subsystem’s internal layering.

## `sources/bpf-next/drivers/ras/amd/atl/access.c`
- Purpose: encapsulates AMD Data Fabric indirect register access through FICAA/FICAD.
- Important symbols: global `df_indirect_mutex` serializes shared PCI config register pairs; `get_accessible_node()` remaps logical node IDs for heterogeneous DF3.5/DF4.5 systems; `__df_indirect_read()` builds FICAA using instance, function, and register fields and supports `DF_BROADCAST`; exported wrappers are `df_indirect_read_instance()` and `df_indirect_read_broadcast()`.
- Dependencies: uses global `df_cfg`, AMD northbridge helpers (`amd_nb_num()`, `node_to_amd_nb()`), and PCI config space APIs.
- Integration role: low-level hardware access layer used by the rest of ATL to query DF topology/configuration.
- Risks: only read path is visible here; accessible-node rewriting is revision-specific and easy to misread; legacy/current FICAA offset split is controlled globally by CPU-family detection in `core.c`.
- Study notes: understand `reg >>= 2` and the legacy `GENMASK(10,2)` path, because the API takes byte offsets but hardware encodes dword register numbers.

## `sources/bpf-next/drivers/ras/amd/atl/core.c`
- Purpose: ATL entrypoint and top-level normalized-to-system-address translation pipeline.
- Important symbols: global `df_cfg`; translation helpers `addr_over_limit`, `legacy_hole_en`, `add_legacy_hole/remove_legacy_hole`, `get_base_addr`; exported pipeline `norm_to_sys_addr()`; CPU-family quirk detection `check_for_legacy_df_access()`; module init/exit registering `convert_umc_mca_addr_to_sys_addr` as a decoder.
- Dependencies: calls externally defined ATL stages `determine_node_id`, `get_address_map`, `denormalize_address`, and `dehash_address`; depends on x86 CPU feature matching, AMD NB presence, and RAS decoder registration.
- Integration role: orchestrates ATL as a reusable decoder service for other RAS code. It also initializes platform-wide DF configuration once at module load.
- Risks: returns `-EINVAL` cast to `unsigned long` on many failures, so callers must treat high unsigned values as errors; hole/base ordering differs for some DF revisions/modes via `late_hole_remove()`.
- Study notes: the translation sequence is explicit and worth memorizing: node selection -> map fetch -> denormalize -> optional base/hole add -> dehash -> final base/hole add -> limit check.

## `sources/bpf-next/drivers/ras/amd/atl/dehash.c`
- Purpose: reverses hardware address hashing for multiple AMD Data Fabric generations and interleave modes.
- Important symbols: per-generation/mode helpers `df2_dehash_addr`, `df3_dehash_addr`, `df3_6chan_dehash_addr`, `df4_dehash_addr`, `df4p5_dehash_addr`, `mi300_dehash_addr`; dispatcher `dehash_address()`.
- Dependencies: consumes `addr_ctx.map` fields populated earlier, `df_cfg.rev`, and many register-field macros from `reg_fields.h` via `internal.h`.
- Integration role: post-denormalization stage in ATL’s address translation pipeline. It transforms SPA candidates by flipping hashed interleave bits back to their physical values.
- Risks: behavior is heavily mode-specific; several modes intentionally no-op because hashing is handled elsewhere or absent; MI300 path mixes channel and die-bit handling and assumes specific hashed bit layouts documented in comments.
- Study notes: the switch in `dehash_address()` is the best summary of which interleave modes are power-of-two, non-power-of-two, or special-cased by earlier stages.

## `sources/bpf-next/drivers/ras/amd/atl/denormalize.c`
- Purpose: reconstructs system physical address bit layout from a normalized address by reinserting channel/die/socket interleave bits and handling non-power-of-two DF4/DF4.5 cases.
- Important symbols: helpers to create bit gaps (`make_space_for_coh_st_id_*`), derive coherent-station IDs (`get_coh_st_id_df2/df4/mi300`, `calculate_coh_st_id`), and insert them (`insert_coh_st_id*`); complex DF4 NP2 and DF4.5 NP2 flows in `denorm_addr_df4_np2()` and `denorm_addr_df4p5_np2()`; final dispatcher `denormalize_address()`.
- Dependencies: relies on `df_cfg`, `addr_ctx.map`, `expand_bits/remove_bits` helpers, and other ATL helpers like `add_base_and_hole/remove_base_and_hole`. Several calculations also depend on logical-vs-physical coherent-station remapping arrays.
- Integration role: this is the most algorithmically dense ATL stage, bridging normalized UMC/CS-local addresses to pre-dehash system-address candidates.
- Risks: DF4.5 NP2 logic searches permutations of lost bits and dropped remainders, so correctness is subtle and performance depends on bounded search; many branches assume exact `intlv_mode` encodings; returning `~0ULL`/`-EINVAL` style errors requires careful caller handling.
- Study notes: separate “power-of-two/common” from “NP2/permutation search” paths. The comments around DF4.5 are unusually strong documentation and explain why brute-force validation against re-normalization is used.

## `sources/bpf-next/drivers/ras/amd/atl/internal.h`
- Purpose: internal ATL contract header defining revision/mode enums, shared data structures, helpers, and debug wrappers.
- Important symbols: `enum df_revisions`, large `enum intlv_modes`, `struct df_config`, `struct dram_addr_map`, `struct addr_ctx`, and `struct df4p5_denorm_ctx`; exported internal prototypes for access/system/map/translation stages; inline bit helpers `expand_bits()` and `remove_bits()`.
- Dependencies: pulls in Linux bitfield/bitops/RAS and AMD node/NB headers, plus `reg_fields.h`.
- Integration role: central type/config definition point for all ATL source files in this subset.
- Risks: this file encodes many hardware assumptions as enums and masks; mistakes here would systematically corrupt all translations. `INVALID_SPA` and error-return conventions coexist, so consumers must distinguish sentinel values from valid addresses.
- Study notes: use this header as the glossary for ATL. `df_cfg` masks/shifts explain how node/die/socket bits are embedded into coherent-station fabric IDs across the rest of the library.
