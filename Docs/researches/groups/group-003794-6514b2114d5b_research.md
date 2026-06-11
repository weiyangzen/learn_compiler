## `sources/bpf-next/include/linux/of.h`
- Core Open Firmware / device tree interface. Defines the in-memory tree model (`struct device_node`, `struct property`), phandle argument containers, iterator helpers, overlay/change-set metadata, and the public lookup/property-reading API used by DT-aware subsystems.
- Important symbols/config: `CONFIG_OF` gates the real API vs stubbed no-op/error-return inlines; `CONFIG_OF_DYNAMIC` adds refcounting and live-tree mutation; `CONFIG_OF_KOBJ`, `CONFIG_OF_OVERLAY`, `CONFIG_OF_NUMA`, `CONFIG_OF_PROMTREE`, and arch guards (`CONFIG_SPARC`) change struct layout and available helpers. The `DEFINE_FREE(device_node, ...)` hook plus scoped iteration macros show newer cleanup-based lifetime management.
- Dependencies/integration: depends on `fwnode` abstraction, kobjects, property helpers, endianness helpers, and `of_device_id` matching. This header is the hub that `of_address`, `of_irq`, `of_graph`, `of_platform`, reserved memory, clocks, DMA, and bus-specific helpers build on.
- Risks/study notes: callers must respect `of_node_get()/of_node_put()` ownership, especially with iterator macros that may return referenced nodes. Many helpers silently become stubs when `CONFIG_OF=n`, so code must tolerate `NULL`, `-ENOSYS`, or false returns. Study the phandle parsing family, overlay/change-set API, and the distinction between compile-time stubs and live-tree mutation paths.

## `sources/bpf-next/include/linux/of_address.h`
- DT address translation/resource extraction layer. It maps `reg`, `ranges`, and `dma-ranges` data into CPU addresses, `struct resource`, and MMIO mappings.
- Important symbols/config: `struct of_pci_range_parser` / `struct of_pci_range`, `of_translate_address()`, `of_translate_dma_address()`, `of_address_to_resource()`, `of_iomap()`, `of_property_read_reg()`, and parser iteration macros. `CONFIG_OF_ADDRESS` controls most real implementations; plain `CONFIG_OF` still exposes `of_address_to_resource()` / `of_iomap()`.
- Dependencies/integration: builds directly on `of.h`, `ioport.h`, and `io.h`; bridges DT encodings into generic resource/MMIO consumers and PCI host parsing.
- Risks/study notes: disabled-config stubs return `OF_BAD_ADDR`, `IOMEM_ERR_PTR(-EINVAL)`, `-ENOSYS`, or false, so users must distinguish “feature absent” from “bad DT data”. `of_range_count()` depends on parser state before iteration; after partial consumption it reports remaining entries, not total count.

## `sources/bpf-next/include/linux/of_clk.h`
- Minimal OF clock binding front-end. It exposes parent-count/name lookup and a bulk DT clock-provider init entry point.
- Important symbols/config: `of_clk_get_parent_count()`, `of_clk_get_parent_name()`, `of_clk_init()`. All real functionality requires both `CONFIG_COMMON_CLK` and `CONFIG_OF`.
- Dependencies/integration: intentionally light forward declarations only; this is an adapter between DT clock descriptions and the common clock framework.
- Risks/study notes: the stub path returns `0`/`NULL`, so callers must not treat those as valid topology without checking config or provider presence.

## `sources/bpf-next/include/linux/of_device.h`
- Device/driver matching and generic device-tree-to-`struct device` helpers. It covers modalias generation, uevent population, DMA setup, and device bus-id creation.
- Important symbols/config: `of_match_device()`, `of_driver_match_device()`, `of_device_modalias()`, `of_device_uevent[_modalias]()`, `of_dma_configure_id()`, and `of_device_make_bus_id()`. Entire real surface is behind `CONFIG_OF`.
- Dependencies/integration: depends on `struct device`, `struct device_driver`, uevent envs, and DT match tables; commonly used in bus code and probe paths.
- Risks/study notes: the non-DT stubs often return success-like `0` for DMA configure and bus-id helpers, so upstream callers rely on higher-level config knowledge rather than strong runtime failures.

## `sources/bpf-next/include/linux/of_dma.h`
- DT registration and lookup API for DMA controllers/routers. It lets DMA providers publish translation callbacks and lets clients request slave channels by OF binding.
- Important symbols/config: `struct of_dma`, `struct of_dma_filter_info`, `of_dma_controller_register()`, `devm_of_dma_controller_register()`, `of_dma_router_register()`, `of_dma_request_slave_channel()`, and built-in translators `of_dma_simple_xlate()` / `of_dma_xlate_by_chan_id()`. Real support needs `CONFIG_DMA_OF`.
- Dependencies/integration: combines DT phandle parsing with `dmaengine` objects and devres cleanup (`devm_add_action_or_reset`).
- Risks/study notes: provider callbacks own interpretation of `struct of_phandle_args`; bad binding assumptions will fail late at channel request time. Stub behavior differs: some functions return `-ENODEV`, some `ERR_PTR(-ENODEV)`, some `NULL`.

## `sources/bpf-next/include/linux/of_fdt.h`
- Flattened Device Tree boot-time and unflattening interface. It covers scanning raw FDT blobs early, exporting initial boot DT pointers, and converting flat data into live `device_node` trees.
- Important symbols/config: `OF_DT_HEADER`, `of_fdt_unflatten_tree()`, `initial_boot_params`, `__dtb_start/__dtb_end`, `of_scan_flat_dt()`, `of_get_flat_dt_prop()`, `early_init_dt_scan_*()`, and `unflatten_device_tree()`. `CONFIG_OF_FLATTREE` and `CONFIG_OF_EARLY_FLATTREE` split “arbitrary FDT handling” from “early boot scanning”.
- Dependencies/integration: used during architecture boot before the full OF tree exists; later hands off to the normal `of.h` world.
- Risks/study notes: many APIs are boot-only in intent (`__initdata`, early scan hooks). The header exposes raw-node handles as `unsigned long` and raw big-endian cell parsing, so consumer code needs exact FDT calling conventions.

## `sources/bpf-next/include/linux/of_graph.h`
- Parser helpers for graph-style DT bindings (`ports`/`port`/`endpoint`). Common in media/display/interconnect descriptions.
- Important symbols/config: `struct of_endpoint`, iterator macros for endpoints/ports, and helpers like `of_graph_parse_endpoint()`, `of_graph_get_remote_endpoint()`, `of_graph_get_remote_port_parent()`, and `of_graph_get_remote_node()`. Real code needs `CONFIG_OF`.
- Dependencies/integration: built on `device_node` traversal and cleanup attributes from `of.h`; used by subsystems that model links rather than parent/child buses.
- Risks/study notes: iterator comments explicitly call out reference ownership when loops break early. Port/endpoint identity comes from `reg` properties, so malformed DT can produce topology lookup failures without compile-time detection.

## `sources/bpf-next/include/linux/of_iommu.h`
- Small OF-to-IOMMU binding shim. It configures IOMMU attachment from a device tree node and exposes reserved-region enumeration.
- Important symbols/config: `of_iommu_configure()` and `of_iommu_get_resv_regions()`. Real support depends on `CONFIG_OF_IOMMU`.
- Dependencies/integration: used during device setup alongside DMA configuration, feeding generic IOMMU code from OF descriptions.
- Risks/study notes: stubbed `of_iommu_configure()` returns `-ENODEV`, which callers must treat as “no OF IOMMU path” rather than necessarily fatal.

## `sources/bpf-next/include/linux/of_irq.h`
- DT interrupt translation front-end. It handles `interrupts`, `interrupt-parent`, `interrupt-map`, MSI domain helpers, and mapping to Linux IRQ numbers/resources.
- Important symbols/config: `struct of_imap_parser`, `struct of_imap_item`, `of_irq_parse_raw()`, `irq_create_of_mapping()`, `of_irq_parse_one()`, `of_irq_get()`, `of_irq_count()`, `of_imap_parser_init()/one()`, MSI helpers, and `irq_of_parse_and_map()`. `CONFIG_OF_IRQ` gates most runtime implementations; PowerMac legacy workarounds are separately guarded.
- Dependencies/integration: depends on `irqdomain`, resources, `of.h`, and phandle args. This header is the bridge from DT interrupt topology to generic IRQ core and MSI domains.
- Risks/study notes: `child_imap[16]` is intentionally fixed-size and assumes address/interrupt cell totals fit that bound. Stubs often return `0` instead of a negative errno for some query helpers, so probe code must know the semantic difference between “IRQ 0 invalid” and “not supported”.

## `sources/bpf-next/include/linux/of_mdio.h`
- OF helpers for MDIO bus and PHY discovery/registration. It supports registering buses from DT, finding PHY/MDIO devices, fixed-link handling, and connecting netdevs to PHYs.
- Important symbols/config: `of_mdiobus_register()`, `devm_of_mdiobus_register()`, `of_mdio_find_device()`, `of_phy_find_device()`, `of_phy_connect()`, `of_phy_get_and_connect()`, `of_phy_register_fixed_link()`, and `of_mdio_parse_addr()`. Enabled with `CONFIG_OF_MDIO`.
- Dependencies/integration: sits between networking PHY APIs and DT nodes. The inline `of_mdio_parse_addr()` demonstrates canonical `reg` parsing plus error logging.
- Risks/study notes: with `CONFIG_OF_MDIO=n`, registration falls back to non-DT `mdiobus_register()` / `devm_mdiobus_register()`, preserving legacy driver behavior. `of_mdio_parse_addr()` hard-checks PHY address `< PHY_MAX_ADDR`; malformed DT fails probe early.

## `sources/bpf-next/include/linux/of_net.h`
- Tiny OF networking helper surface. It extracts PHY interface mode, MAC addresses, and associated net devices from DT.
- Important symbols/config: `of_get_phy_mode()`, `of_get_mac_address()`, `of_get_mac_address_nvmem()`, `of_get_ethdev_address()`, `of_find_net_device_by_node()`. Requires both `CONFIG_OF` and `CONFIG_NET`.
- Dependencies/integration: used in Ethernet/mac drivers to normalize common DT properties and NVMEM-backed MAC sourcing.
- Risks/study notes: all stubs return `-ENODEV`/`NULL`, so callers must usually treat missing OF support as non-fatal and continue with platform/default configuration.

## `sources/bpf-next/include/linux/of_pci.h`
- Narrow OF/PCI glue. It finds child nodes by `devfn`, extracts PCI `devfn` from nodes, applies probe-only policy, and maps PCI interrupts through OF IRQ code.
- Important symbols/config: `of_pci_find_child_device()`, `of_pci_get_devfn()`, `of_pci_check_probe_only()`, `of_irq_parse_and_map_pci()`. DT/PCI helpers require both `CONFIG_OF` and `CONFIG_PCI`; IRQ mapping additionally depends on `CONFIG_OF_IRQ`.
- Dependencies/integration: consumed by PCI host and endpoint enumeration paths that need DT metadata.
- Risks/study notes: stub values are mixed (`NULL`, `-EINVAL`, `0`), so callers cannot assume uniform errno-style failure behavior.

## `sources/bpf-next/include/linux/of_pdt.h`
- Alternative tree-building interface for PROM-backed Open Firmware systems. Rather than consuming a flat blob, it defines callback ops for querying firmware properties and topology live.
- Important symbols/config: `struct of_pdt_ops`, `prom_early_alloc()`, and `of_pdt_build_devicetree()`. The ops cover property enumeration, property length/value fetches, child/sibling traversal, and path conversion.
- Dependencies/integration: integrates with firmware PROM services and feeds the kernel’s `device_node` representation.
- Risks/study notes: property iteration assumes a fixed 32-byte temporary buffer for names via `nextprop()`. This path is specialized and firmware-callback driven, so review alongside platform PROM code rather than generic FDT logic.

## `sources/bpf-next/include/linux/of_platform.h`
- DT-to-platform-device population API. It allocates/registers `platform_device`s from tree nodes and supports auxdata-based naming/platform-data overrides.
- Important symbols/config: `struct of_dev_auxdata`, `OF_DEV_AUXDATA`, `of_device_alloc()/add()/register()`, `of_find_device_by_node()`, `of_platform_bus_probe()`, `of_platform_populate()`, `of_platform_default_populate()`, and devm depopulate/populate helpers. Creation/population paths require `CONFIG_OF_ADDRESS`.
- Dependencies/integration: bridges OF nodes into Linux’s platform bus. `of_dev_auxdata` is explicitly documented as compatibility glue for legacy naming/platform_data consumers.
- Risks/study notes: auxdata use is described as last resort, which matters for architectural cleanup. Disabled-config stubs return `-ENODEV` or `NULL`, letting higher-level bus code compile without DT support.

## `sources/bpf-next/include/linux/of_reserved_mem.h`
- DT reserved-memory assignment API. It models reserved regions, region-specific ops, and per-device attachment/release helpers.
- Important symbols/config: `struct reserved_mem`, `struct reserved_mem_ops`, `RESERVEDMEM_OF_DECLARE`, `of_reserved_mem_device_init_by_idx()/by_name()`, `of_reserved_mem_lookup()`, and region-to-resource/count helpers. Real behavior depends on `CONFIG_OF_RESERVED_MEM`.
- Dependencies/integration: builds on the `_OF_DECLARE` mechanism from `of.h`, so reserved-memory providers self-register by compatible string. Device attachment is usually part of DMA/shared-memory bring-up.
- Risks/study notes: the convenience wrapper `of_reserved_mem_device_init(dev)` implicitly uses `dev->of_node` index 0. Provider ops include both FDT-node-time and device-time hooks, so initialization spans early boot and later device probe.

## `sources/bpf-next/include/linux/oid_registry.h`
- Central enumeration of recognized ASN.1 OIDs plus lookup/formatting entry points.
- Important symbols/config: `enum OID` is the ABI surface; comments state its exact line formatting is consumed by `build_OID_registry.pl` to generate `look_up_OID()` data. Public helpers are `look_up_OID()`, `parse_OID()`, and `sprint_oid()`.
- Dependencies/integration: used by certificate, signature, PKCS, TPM, and authentication parsers that want symbolic IDs instead of raw BER/DER OIDs.
- Risks/study notes: the generated-data dependency means editing enum formatting is build-sensitive, not just style-sensitive. Unknown OIDs collapse to `OID__NR`, so callers must handle both recognized and unrecognized objects.

## `sources/bpf-next/include/linux/olpc-ec.h`
- OLPC embedded-controller command and driver contract header.
- Important symbols/config: command constants (`EC_FIRMWARE_REV`, `EC_SCI_QUERY`, etc.), SCI-source bit masks, `struct olpc_ec_driver`, and exported command/wakeup/query helpers. Real implementation is behind `CONFIG_OLPC_EC`.
- Dependencies/integration: ties platform drivers to a single EC backend via register/callback hooks and exposes sleep/wakeup coordination.
- Risks/study notes: command numbers and SCI bit definitions are hardware ABI. Stub support is partial: `olpc_ec_cmd()` returns `-ENODEV`, but some wakeup helpers are no-ops and only `olpc_ec_wakeup_available()` reports false.

## `sources/bpf-next/include/linux/omap-dma.h`
- Large legacy OMAP DMA API/header. It defines register/bit constants, channel/device descriptors, platform data, and the old procedural DMA control surface.
- Important symbols/config: many register/IRQ/errata macros; `struct omap_dma_channel_params`, `struct omap_dma_lch`, `struct omap_system_dma_plat_info`; APIs like `omap_request_dma()`, `omap_free_dma()`, and, under USB/FB configs, transfer programming/start/stop helpers. Comments explicitly say new code should prefer generic `dmaengine`.
- Dependencies/integration: highly platform-specific, mixing core DMA bookkeeping, SoC capability flags, and per-board slave mapping. Uses `CONFIG_ARCH_OMAP1`, `CONFIG_ARCH_OMAP2PLUS`, `CONFIG_USB_OMAP`, and `CONFIG_FB_OMAP`.
- Risks/study notes: this is effectively hardware ABI plus legacy kernel ABI. Many macros encode silicon errata/workarounds and mode bits, so mistakes here are low-level and architecture-coupled. Study the struct layout and conditional APIs before touching any caller.

## `sources/bpf-next/include/linux/omap-gpmc.h`
- OMAP GPMC controller public definitions for NAND/OneNAND/timing setup.
- Important symbols/config: `GPMC_CONFIG_WP`, IRQ-domain constants, `struct gpmc_nand_ops`, `struct gpmc_onenand_info`, `gpmc_omap_get_nand_ops()`, `gpmc_omap_onenand_set_timings()`, timing/programming helpers, CS request/free, and DT settings readout. Provider availability depends on `CONFIG_OMAP_GPMC`.
- Dependencies/integration: depends on `platform_data/gpmc-omap.h` types and on DT for `gpmc_read_settings_dt()`. This is the controller-facing interface consumed by memory-device drivers and platform setup code.
- Risks/study notes: timing/programming helpers expose direct hardware configuration knobs; wrong values are board-specific failure territory. The header itself lacks include guards around the file body start, so it assumes inclusion discipline from surrounding build context.

## `sources/bpf-next/include/linux/omap-iommu.h`
- Minimal OMAP-specific IOMMU save/restore and domain activation API.
- Important symbols/config: `omap_iommu_save_ctx()`, `omap_iommu_restore_ctx()`, `omap_iommu_domain_deactivate()`, `omap_iommu_domain_activate()`. Real behavior is gated by `CONFIG_OMAP_IOMMU`.
- Dependencies/integration: hooks platform PM/state transitions and domain lifecycle into the generic IOMMU layer.
- Risks/study notes: stubs return `-ENODEV` for domain activation calls, so consumers must be robust to the platform feature being compiled out.

## `sources/bpf-next/include/linux/omap-mailbox.h`
- Tiny OMAP mailbox ABI header.
- Important symbols/config: `mbox_msg_t` typedef and `omap_mbox_message(data)` cast helper to `u32`.
- Dependencies/integration: used by OMAP interprocessor communication code to normalize message representation.
- Risks/study notes: the cast truncates to 32 bits intentionally; callers must know mailbox payload width constraints.

## `sources/bpf-next/include/linux/omapfb.h`
- OMAP framebuffer platform-data header.
- Important symbols/config: `struct omap_lcd_config`, `struct omapfb_platform_data`, and `omapfb_set_lcd_config()`. It imports UAPI definitions from `uapi/linux/omapfb.h`.
- Dependencies/integration: board/platform code uses this to seed display controller/panel identity and GPIO/data-line configuration.
- Risks/study notes: fixed-size `panel_name` / `ctrl_name` arrays imply legacy string ABI constraints.

## `sources/bpf-next/include/linux/once.h`
- One-time execution helper built on static keys. Intended for fast-path “run initialization exactly once” semantics.
- Important symbols/config: internal helpers `__do_once_*`, macros `DO_ONCE()`, `DO_ONCE_SLEEPABLE()`, and convenience wrappers `get_random_once()` / `get_random_sleepable_once()`. Each call site gets its own static `___done` and `___once_key`.
- Dependencies/integration: relies on jump labels/static keys, module ownership (`THIS_MODULE`), and context-specific start/done helpers.
- Risks/study notes: comment explicitly warns that two separate `DO_ONCE()` call sites are independent; shared one-time behavior requires a common wrapper function. There are distinct atomic/non-sleepable and sleepable variants, so context misuse matters.

## `sources/bpf-next/include/linux/once_lite.h`
- Simpler “call once” macro family without static-key patching.
- Important symbols/config: `DO_ONCE_LITE()`, `DO_ONCE_LITE_IF()`, and the internal `__ONCE_LITE_IF()` state machine using a static `.data..once` boolean.
- Dependencies/integration: header-only and type-light; meant for cheaper/less optimized single-shot logic.
- Risks/study notes: unlike `DO_ONCE()`, there is no explicit locking or patch-out mechanism here; the semantics are “best effort single execution per call site” driven by a plain static flag. The macro returns the condition value, not whether the function ran.

## `sources/bpf-next/include/linux/oom.h`
- Public OOM-killer control and metadata header.
- Important symbols/config: `enum oom_constraint`, `struct oom_control`, origin/victim flag helpers, `check_stable_address_space()`, `oom_badness()`, `out_of_memory()`, notifier registration, and global enable/disable controls.
- Dependencies/integration: ties scheduler/task state, memcg, nodemasks, and MM fault handling into the OOM path.
- Risks/study notes: `check_stable_address_space()` is a subtle MM safety gate around OOM reaping and page faults; it returns `VM_FAULT_SIGBUS` when mappings are unstable. `struct oom_control` fields mix caller-supplied inputs and internal selection state, so only part of it is for setup.

## `sources/bpf-next/include/linux/openvswitch.h`
- Small kernel-private extension atop the UAPI Open vSwitch header.
- Important symbols/config: includes `uapi/linux/openvswitch.h` and adds `OVS_CLONE_ATTR_EXEC`.
- Dependencies/integration: extends the netlink action attribute namespace for kernel-side OVS clone behavior.
- Risks/study notes: this is protocol/ABI-sensitive; the comment defines semantics for flow-key preservation during clone execution.

## `sources/bpf-next/include/linux/osq_lock.h`
- Optimistic spinning queue lock definition used by sleeping locks such as mutexes and rwsems.
- Important symbols/config: `struct optimistic_spin_queue`, `OSQ_UNLOCKED_VAL`, `OSQ_LOCK_UNLOCKED`, `osq_lock_init()`, `osq_lock()`, `osq_unlock()`, and `osq_is_locked()`.
- Dependencies/integration: depends only on atomics here, but plugs into lock internals elsewhere as an MCS-like queue.
- Risks/study notes: the `tail` field stores an encoded CPU identifier, so this is tightly coupled to implementation details outside the header. Only the simple initialization/state contract is visible here.

## `sources/bpf-next/include/linux/overflow.h`
- Generic integer overflow-checking and size-calculation helper library.
- Important symbols/config: primitive checked ops (`check_add/sub/mul/shl_overflow`), wrapping ops, type-range checks (`overflows_type`, `castable_to_type`), range guards, and saturated `size_mul/add/sub`, `array_size`, `struct_size`, `DEFINE_FLEX`, etc.
- Dependencies/integration: leans heavily on compiler builtins, constant-expression selection, and type-introspection macros from core compiler headers. It underpins hardened allocation-size and bounds calculations across the kernel.
- Risks/study notes: many helpers deliberately preserve attempted results even on overflow, so callers must still check the boolean return. `DEFINE_FLEX`/`__counted_by` helpers are compile-time heavy and intended to make flexible-array sizing less error-prone, but misuse can still hide in implicit type conversions if callers bypass these wrappers.

## `sources/bpf-next/include/linux/packing.h`
- Bitfield packing/unpacking framework for structured binary layouts.
- Important symbols/config: `packed_field_u8/u16`, `PACKED_FIELD()`, quirks flags (`QUIRK_MSB_ON_THE_RIGHT`, `QUIRK_LITTLE_ENDIAN`, `QUIRK_LSW32_IS_FIRST`), primitive `pack()/unpack()/packing()`, and structured `pack_fields_*` / `unpack_fields_*`. Large generated `CHECK_PACKED_FIELDS_*` macros enforce compile-time ordering/overlap/size rules.
- Dependencies/integration: combines bitops, array-size/build-bug machinery, and `_Generic` dispatch to validate static field tables before runtime packing.
- Risks/study notes: field descriptors require descending bit ranges (`startbit >= endbit`) and 1/2/4/8-byte unpacked storage sizes only. The generated checker only supports arrays up to 50 fields unless regenerated, which is an explicit maintenance constraint.

## `sources/bpf-next/include/linux/padata.h`
- Parallel-data processing API for ordered parallelism and multithreaded chunking.
- Important symbols/config: job structs (`padata_priv`, `padata_mt_job`), internal scheduling structs (`padata_list`, `padata_serial_queue`, `parallel_data`, `padata_shell`, `padata_instance`), and APIs like `padata_alloc()`, `padata_do_parallel()`, `padata_do_serial()`, `padata_do_multithreaded()`, and `padata_set_cpumask()`. Real support needs `CONFIG_PADATA`.
- Dependencies/integration: combines per-CPU lists, workqueues, kobjects, RCU-swappable control structures, and CPU masks to provide ordered completion after parallel execution.
- Risks/study notes: ordering is sequence-number based, so job lifetime and callback CPU selection matter. The `!CONFIG_PADATA` fallback still runs `thread_fn` synchronously for multithreaded jobs, which preserves semantics but removes parallelism.

## `sources/bpf-next/include/linux/page-flags-layout.h`
- Compile-time layout math for `page->flags` high-bit fields.
- Important symbols/config: derives `ZONES_SHIFT/WIDTH`, `SECTIONS_WIDTH`, `NODES_WIDTH`, `KASAN_TAG_WIDTH`, `LAST_CPUPID_*`, `LRU_REFS_WIDTH`, `NR_NON_PAGEFLAG_BITS`, and `NR_UNUSED_PAGEFLAG_BITS`, with hard `#error` guards when flags do not fit.
- Dependencies/integration: depends on zone count, sparsemem mode, NUMA, KASAN, and page flag counts from generated bounds and memory config headers.
- Risks/study notes: this file is pure layout policy; many other MM headers assume these widths are correct. The `NODE_NOT_IN_PAGE_FLAGS` and `LAST_CPUPID_NOT_IN_PAGE_FLAGS` macros signal structural fallback paths elsewhere.

## `sources/bpf-next/include/linux/page-flags.h`
- Main page/folio flag API and policy header. It defines `enum pageflags`, compound-page metadata handling, page-type tagging, and a large macro-generated accessor surface for page and folio state bits.
- Important symbols/config: `compound_head()` machinery, `page_folio()`, `folio_page()`, the `PAGEFLAG`/`FOLIO_FLAG` families, state helpers like `folio_test_uptodate()`, `folio_mark_uptodate()`, `PageHuge()`, page-type enums (`PGTY_*`), and free/prep flag masks. Many behaviors vary with `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_MMU`, `CONFIG_SWAP`, `CONFIG_KSM`, and more.
- Dependencies/integration: central to MM, filesystems, swap, migration, compaction, buddy allocator, and hugetlb/folio code. It also coordinates with `page-flags-layout.h`, `page_ext`, and arch/debug options.
- Risks/study notes: this is packed with policy distinctions (`PF_HEAD`, `PF_NO_TAIL`, `PF_SECOND`, etc.); using the wrong accessor on head/tail/typed pages is a correctness bug. Barriers around `PG_uptodate` are explicitly documented and are easy to overlook. Page-type bits reuse `page_type` rather than `flags`, so typed-page users must not mix those domains casually.

## `sources/bpf-next/include/linux/page-isolation.h`
- Interface for pageblock isolation used by memory hotplug, CMA, and compaction-style workflows.
- Important symbols/config: isolate-bit helpers, `enum pb_isolate_mode`, `init_pageblock_migratetype()`, `start_isolate_page_range()`, `undo_isolate_page_range()`, `test_pages_isolated()`, and `page_is_unmovable()`. `CONFIG_MEMORY_ISOLATION` controls whether pageblock-isolate bit helpers are real or stubbed.
- Dependencies/integration: sits on top of pageblock migratetype metadata and zone/page structures.
- Risks/study notes: the mode enum changes what counts as acceptable during isolation, especially around `PageHWPoison()` and `PageOffline()`. Stubs simply report false/no-op for per-pageblock isolate state, but the range APIs remain declared and must be implemented elsewhere.

## `sources/bpf-next/include/linux/page_counter.h`
- Hierarchical page accounting structure for memcg-like controllers.
- Important symbols/config: `struct page_counter` fields for usage, watermarks, min/low/high/max protection, parent linkage, and fail counting; APIs for charge/uncharge/try-charge and limit/protection updates. `PAGE_COUNTER_MAX` depends on word size and `PAGE_SIZE`.
- Dependencies/integration: used by memory-control subsystems; integrates atomics, cacheline padding, and optional protection calculations under `CONFIG_MEMCG` or `CONFIG_CGROUP_DMEM`.
- Risks/study notes: comments show which fields are hot and cacheline-isolated; performance-sensitive code relies on that layout. `page_counter_set_high()` is just `WRITE_ONCE`, while `set_max()` is a full function, so limit types have different update semantics.

## `sources/bpf-next/include/linux/page_ext.h`
- Optional per-page extension storage framework. It gives subsystems a place to attach auxiliary metadata to every page.
- Important symbols/config: `struct page_ext_operations`, `enum page_ext_flags`, `struct page_ext`, global sizing flags (`early_page_ext`, `page_ext_size`), lookup/get/put APIs, and iterator helpers/macros. Everything real is behind `CONFIG_PAGE_EXTENSION`.
- Dependencies/integration: backs features like page owner and page table check; sparsemem vs flatmem affects initialization and iteration fast paths.
- Risks/study notes: users must pair `page_ext_get()` with `page_ext_put()`. Iterator helpers require RCU read lock, and sparsemem can force slow-path section lookups when crossing section boundaries.

## `sources/bpf-next/include/linux/page_frag_cache.h`
- Fragment allocator front-end for splitting pages into smaller packet/buffer allocations.
- Important symbols/config: encoded-page bit layout (`PAGE_FRAG_CACHE_ORDER_MASK`, `PAGE_FRAG_CACHE_PFMEMALLOC_BIT`), `page_frag_cache_init()`, `page_frag_cache_is_pfmemalloc()`, drain APIs, and aligned allocation helpers.
- Dependencies/integration: used heavily in networking/storage fast paths via `struct page_frag_cache` from task/MM types.
- Risks/study notes: alignment API requires power-of-two `align` and warns otherwise. The encoded-page scheme packs order and pfmemalloc state into one word, so consumers must not treat it as a raw page pointer.

## `sources/bpf-next/include/linux/page_idle.h`
- Compatibility layer for page-idle/young tracking when 64-bit page flags do not have room.
- Important symbols/config: under `CONFIG_PAGE_IDLE_FLAG && !CONFIG_64BIT`, it reimplements `folio_test/set/test_clear_young()` and `folio_test/set/clear_idle()` via `page_ext` bits.
- Dependencies/integration: bridges `page-flags.h` API names to `page_ext` storage so upper layers can use a uniform interface.
- Risks/study notes: every operation acquires/releases a `page_ext`, so the fallback path is more expensive and can return false/no-op if page extensions are unavailable.

## `sources/bpf-next/include/linux/page_owner.h`
- Optional page-allocation provenance tracking interface.
- Important symbols/config: `page_owner_inited` static key, `page_owner_ops`, and wrappers for set/reset/split/copy/dump owner metadata plus migrate-reason tagging. Enabled by `CONFIG_PAGE_OWNER`.
- Dependencies/integration: implemented on top of `page_ext`; the static key keeps hot allocation/free paths cheap when disabled.
- Risks/study notes: all public wrappers are conditional fast paths, so callers should treat them as instrumentation hooks only, not as logic-bearing state transitions.

## `sources/bpf-next/include/linux/page_ref.h`
- Reference-count API for `struct page` / `struct folio`, with optional debug tracepoints.
- Important symbols/config: ref getters/setters/add/sub/inc/dec, freeze/unfreeze primitives, `folio_try_get()`, and tracepoint-decorated debug hooks enabled by `CONFIG_DEBUG_PAGE_REF`.
- Dependencies/integration: depends on MM types, atomics, page/folio conversion from `page-flags.h`, and tracepoint infrastructure. It is one of the core MM hot-path headers.
- Risks/study notes: freeze/unfreeze are special synchronization primitives for migration/splitting; callers must obey exact expected counts. Debug instrumentation is entirely wrapper-based, so normal semantics remain in the atomic ops regardless of tracing state.

## `sources/bpf-next/include/linux/page_reporting.h`
- Free-page reporting device interface, typically for hypervisor/guest memory hinting.
- Important symbols/config: `PAGE_REPORTING_CAPACITY`, `PAGE_REPORTING_ORDER_UNSPECIFIED`, `struct page_reporting_dev_info`, and register/unregister APIs.
- Dependencies/integration: uses `scatterlist`, delayed work, zones/pages, and a device-provided `report()` callback to mark pages as “reported”.
- Risks/study notes: `PAGE_REPORTING_CAPACITY` must stay power-of-two per comment, implying algorithmic assumptions elsewhere. The header exposes state and callback contract but not locking/worker policy; those must be studied in implementation.

## `sources/bpf-next/include/linux/page_table_check.h`
- Optional runtime page-table integrity checker hooks.
- Important symbols/config: `page_table_check_disabled` static key, `page_table_check_ops`, and wrappers for alloc/free zeroing plus PTE/PMD/PUD clear/set checks. Real code exists only under `CONFIG_PAGE_TABLE_CHECK`.
- Dependencies/integration: integrates with MM page-table modification paths and `page_ext`-backed metadata.
- Risks/study notes: all wrappers short-circuit on a static key, so overhead is intended to be near-zero when disabled. Callers must use the range/set helpers consistently or the checker loses coverage.

## `sources/bpf-next/include/linux/pageblock-flags.h`
- Pageblock-level flag/migratetype definitions and accessors.
- Important symbols/config: `enum pageblock_bits`, `NR_PAGEBLOCK_BITS`, migratetype masks, `pageblock_order` derivation from hugepage/THP config, pageblock alignment helpers, and get/set/clear APIs for migratetype and compaction-skip/isolate bits.
- Dependencies/integration: foundational for buddy allocator grouping, compaction, CMA, memory isolation, and hugepage-aware block sizing.
- Risks/study notes: `pageblock_order` is config-dependent and can be runtime-variable with variable hugepage sizes, so users must not bake assumptions about block size. Isolation uses a separate bit from migratetype, which is an important semantic distinction for offlining and CMA.
