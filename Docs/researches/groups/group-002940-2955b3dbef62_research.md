## `sources/bpf-next/drivers/of/fdt.c`
- Purpose: core flattened device tree (FDT) ingest path for early boot and later unflattening into live `struct device_node` trees; also owns many `/chosen`, memory, initrd, crashdump, and root-cell helpers.
- Important symbols/config: `of_fdt_limit_memory()`, `__unflatten_device_tree()`, `of_fdt_unflatten_tree()`, `early_init_dt_verify()/scan()/scan_nodes()`, `early_init_dt_scan_memory()`, `early_init_dt_scan_chosen()`, `unflatten_device_tree()`. Gated heavily by `CONFIG_OF_EARLY_FLATTREE`, `CONFIG_OF_KOBJ`, `CONFIG_SYSFS`, `CONFIG_SERIAL_EARLYCON`, `CONFIG_CRASH_DUMP`, `CONFIG_KEXEC_HANDOVER`, `CONFIG_BLK_DEV_INITRD`.
- Dependencies/integration: built on `libfdt`, `memblock`, `of_private.h`, arch hooks like `early_init_dt_add_memory_arch()`, and global DT state such as `initial_boot_params`, `of_root`, `dt_root_{addr,size}_cells`; calls into alias scan, reserved-memory scan, randomness, earlycon, kexec handover, and sysfs export.
- Risks/study notes: many routines mutate the boot FDT in place (`fdt_setprop`, `fdt_delprop`, `fdt_nop_property`), so CRC tracking (`of_fdt_crc32`) and ordering matter; unflattening is two-pass and uses raw pointer bump allocation with an end marker check; node order is manually reversed to preserve DTS order expectations; several helpers assume root `#address-cells/#size-cells` were initialized first.

## `sources/bpf-next/drivers/of/fdt_address.c`
- Purpose: translates `reg` addresses from flat DT nodes up parent buses to CPU physical addresses without needing the fully unflattened tree.
- Important symbols/config: `struct of_bus`, default callbacks `fdt_bus_default_*`, `fdt_translate_one()`, `fdt_translate_address()`, exported `of_flat_dt_translate_address()`.
- Dependencies/integration: uses `libfdt`, `of_read_number()`, `initial_boot_params`, and count-validation macros from `of_private.h`; current file only registers the generic/default bus translator.
- Risks/study notes: translation stops if counts are invalid or `ranges` mapping misses; `#size-cells == 0` is treated as non-translatable; only the first `reg` address tuple is handled here, so callers must know that semantic.

## `sources/bpf-next/drivers/of/irq.c`
- Purpose: resolves DT interrupt descriptions into Linux IRQ mappings, including `interrupt-parent`, `interrupt-map`, MSI parent/domain discovery, and interrupt-controller init ordering.
- Important symbols/config: `irq_of_parse_and_map()`, `of_irq_find_parent()`, `of_irq_parse_raw()`, `of_irq_parse_one()`, `of_irq_get()`, `of_irq_init()`, `of_msi_xlate()`, `of_msi_get_domain()`. Includes workaround list `of_irq_imap_abusers`.
- Dependencies/integration: depends on live OF APIs, IRQ domain core, `of_private.h`, device hierarchy, and phandle parsing; returns `-EPROBE_DEFER` when IRQ domains are not registered yet.
- Risks/study notes: reference management is central and mostly manual; `interrupt-map` parsing is sensitive to `#address-cells`/`#interrupt-cells` and mask math; some controllers intentionally bypass generic `interrupt-map` handling; `of_irq_init()` topologically processes controllers by parent links and can leave partially initialized state on callback failures.

## `sources/bpf-next/drivers/of/kexec.c`
- Purpose: clones and rewrites the current FDT for the next kernel during kexec/kdump, including initrd, crash metadata, KHO handover metadata, RNG seeds, and IMA buffer handling.
- Important symbols/config: `of_kexec_alloc_and_setup_fdt()`, `fdt_find_and_del_mem_rsv()`, `do_get_kexec_buffer()`, `remove_ima_buffer()`, `setup_ima_buffer()`, `kho_add_chosen()`. Uses `FDT_EXTRA_SPACE` and `RNG_SEED_SIZE`.
- Dependencies/integration: built on `libfdt`, live `initial_boot_params`, memblock reservation semantics, `of_chosen`, IMA hooks, RNG APIs, and kexec image fields (`elf_load_addr`, `ima_buffer_*`, `kho.*`, crash ranges).
- Risks/study notes: correctness depends on removing stale memreserve entries for the current DT and prior initrd/IMA buffers; many `fdt_delprop` failures are tolerated only for `-FDT_ERR_NOTFOUND`; crash-mode logic appends multiple address-range properties and reserve entries that must stay in sync.

## `sources/bpf-next/drivers/of/kobj.c`
- Purpose: sysfs/kobject plumbing for OF nodes and properties.
- Important symbols/config: `of_node_ktype`, `__of_add_property_sysfs()`, `__of_remove_property_sysfs()`, `__of_update_property_sysfs()`, `__of_attach_node_sysfs()`, `__of_detach_node_sysfs()`, helper `safe_name()`.
- Dependencies/integration: relies on `of_kset`, `kobject`/`kernfs`/`sysfs` state, `struct property.attr`, and `of_private.h`; behavior is mostly compiled out when `CONFIG_OF_KOBJ` or `CONFIG_SYSFS` are disabled.
- Risks/study notes: duplicate property names are renamed in sysfs with `#N` suffixes; `security-*` properties intentionally expose zero-length data and mode `0400`; attach/detach paths assume proper node lifetime and `kobj.state_*` state tracking.

## `sources/bpf-next/drivers/of/module.c`
- Purpose: module auto-loading helpers derived from DT modalias strings.
- Important symbols/config: `of_modalias()` builds `of:N...T...C...` strings from node name/type/compatible list; `of_request_module()` allocates the exact buffer and calls `request_module()`.
- Dependencies/integration: uses OF string/property iteration helpers and standard module loader APIs.
- Risks/study notes: spaces in compatible strings are normalized to underscores; size handling is careful because `snprintf(NULL, 0, ...)` is used to compute allocation length first.

## `sources/bpf-next/drivers/of/of_kunit_helpers.c`
- Purpose: KUnit resource-managed wrappers for OF operations, mainly overlay apply/remove and `of_node_put()`.
- Important symbols/config: `of_root_kunit_skip()`, `of_overlay_fdt_apply_kunit()`, `of_node_put_kunit()`, `KUNIT_DEFINE_ACTION_WRAPPER(...)`; overlay helper is gated by `CONFIG_OF_OVERLAY && CONFIG_OF_EARLY_FLATTREE`.
- Dependencies/integration: ties KUnit resource cleanup into overlay removal and node ref dropping; uses exported overlay APIs and `of_root`.
- Risks/study notes: `of_root_kunit_skip()` explicitly skips arm64/riscv ACPI cases where no DT root exists; overlay helper stores a copied overlay ID so teardown can remove even if caller scope ends.

## `sources/bpf-next/drivers/of/of_numa.c`
- Purpose: parses NUMA topology from DT CPU, memory, and distance-map nodes.
- Important symbols/config: `of_numa_parse_cpu_nodes()`, `of_numa_parse_memory_nodes()`, `of_numa_parse_distance_map_v1()`, `of_node_to_nid()`, `of_numa_init()`.
- Dependencies/integration: uses OF address/resource helpers, `numa_add_memblk()`, `numa_set_distance()`, `numa_nodes_parsed`, and arch NUMA definitions from `asm/numa.h`.
- Risks/study notes: `numa-node-id` errors are tolerated only when the property is absent; invalid IDs or malformed distance values abort parsing; `of_node_to_nid()` walks parents, so placement can inherit from ancestors.

## `sources/bpf-next/drivers/of/of_private.h`
- Purpose: private OF internals header collecting defaults, internal APIs, feature-gated stubs, and shared helper macros.
- Important symbols/config: `struct alias_prop`, `OF_ROOT_NODE_{ADDR,SIZE}_CELLS_DEFAULT`, `OF_PHANDLE_ILLEGAL`, `OF_MAX_ADDR_CELLS`, `OF_CHECK_COUNTS()`, `is_pseudo_property()`, internal change/sysfs/overlay/unflatten prototypes.
- Dependencies/integration: central contract across this directory; many functions disappear behind `CONFIG_OF_DYNAMIC`, `CONFIG_OF_KOBJ`, `CONFIG_OF_OVERLAY`, `CONFIG_OF_ADDRESS`, `CONFIG_OF_RESOLVE`, `CONFIG_KUNIT`.
- Risks/study notes: comments distinguish “double-underscore” helpers that bypass reference-taking and therefore require tree locking or detached-tree use; many callers depend on stubbed no-op behavior when configs are off.

## `sources/bpf-next/drivers/of/of_reserved_mem.c`
- Purpose: early reservation, optional dynamic allocation, later initialization, and per-device assignment of `/reserved-memory` regions.
- Important symbols/config: `fdt_scan_reserved_mem()`, `fdt_scan_reserved_mem_late()`, `alloc_reserved_mem_array()`, `__reserved_mem_alloc_size()`, `fdt_init_reserved_mem_node()`, `of_reserved_mem_device_init_by_{idx,name}()`, `of_reserved_mem_lookup()`. Uses static `reserved_mem_array[MAX_RESERVED_REGIONS]`.
- Dependencies/integration: built on memblock, flat DT helpers, reserved-memory driver table `__reservedmem_of_table[]`, OF platform/resource APIs, and per-region `reserved_mem_ops`.
- Risks/study notes: dynamic allocations are deferred until all static `reg` reservations are handled to avoid collisions; overlap detection is post-sort and advisory via logs; failed region-specific init may free/clear reservations; device assignment bookkeeping uses a global list protected by a mutex.

## `sources/bpf-next/drivers/of/of_test.c`
- Purpose: KUnit coverage for basic DT presence and OF address resource-bound calculations.
- Important symbols/config: suites `of_dtb` and `of_address`; tests `of_dtb_root_node_found_by_path`, `of_dtb_root_node_populates_of_root`, parameterized `of_address_resource_bounds`.
- Dependencies/integration: uses `of_root_kunit_skip()`, `__of_address_resource_bounds()` (exported-for-KUnit path), and conditionally requires `CONFIG_OF_EARLY_FLATTREE`/`CONFIG_OF_ADDRESS`.
- Risks/study notes: address-bound cases explicitly exercise zero-size, overflow, and `resource_size_t` width-dependent behavior, so they are useful for ABI-sensitive reasoning.

## `sources/bpf-next/drivers/of/overlay.c`
- Purpose: main live-tree overlay engine: unflatten overlay DTB, resolve fragments and symbols, build an `of_changeset`, apply/remove it, and notify listeners.
- Important symbols/config: `struct overlay_changeset`, `struct fragment`, `of_overlay_fdt_apply()`, `of_overlay_remove()`, `of_overlay_remove_all()`, `build_changeset*()`, `find_target()`, notifier registration APIs, corruption flags `DTSF_APPLY_FAIL/DTSF_REVERT_FAIL`.
- Dependencies/integration: coordinates with `of_resolve_phandles()`, changeset APIs, `of_mutex`, overlay-specific phandle mutex, IDR/list tracking, and live-tree `__symbols__` node semantics.
- Risks/study notes: overlay application is explicitly non-atomic if notifiers fail after partial success; removal is blocked unless the overlay is topmost and non-overlapping with later overlays; memory-leak warnings exist for properties applied onto non-overlay nodes because removal cannot free those allocations cleanly.

## `sources/bpf-next/drivers/of/overlay_test.c`
- Purpose: KUnit tests for test-managed overlay application and cleanup behavior.
- Important symbols/config: tests `of_overlay_apply_kunit_apply`, `..._platform_device`, `..._cleanup`; relies on `kunit_overlay_test`, `of_overlay_apply_kunit()`, and managed `of_node_put_kunit()`.
- Dependencies/integration: validates that applying an overlay adds a live DT node and a platform device, and that KUnit cleanup removes both.
- Risks/study notes: skips when OF root or overlay support is missing; cleanup test builds a fake KUnit context specifically to verify automatic teardown semantics.

## `sources/bpf-next/drivers/of/pdt.c`
- Purpose: alternative tree construction path from Open Firmware/PROM callbacks instead of a flat DTB.
- Important symbols/config: `of_pdt_build_devicetree()`, `of_pdt_create_node()`, `of_pdt_build_tree()`, `of_pdt_build_prop_list()`, arch-specific `of_pdt_build_full_name()` and unique-ID handling.
- Dependencies/integration: depends on caller-provided `struct of_pdt_ops`, early PROM allocator, and then reuses common alias scanning.
- Risks/study notes: property values are early-copied and nul-terminated opportunistically; non-SPARC fallback path fabricates names when `pkg2path()` fails; tree nodes are created directly as live nodes rather than via unflattening.

## `sources/bpf-next/drivers/of/platform.c`
- Purpose: turns DT nodes into Linux `platform_device`/AMBA devices, supports bulk population/depopulation, default arch init-time population, and dynamic reconfig notifications.
- Important symbols/config: `of_device_alloc/add/register`, `of_platform_device_create()`, `of_platform_populate()`, `of_platform_default_populate()`, `of_platform_depopulate()`, `devm_of_platform_populate()`, notifier `of_platform_notify()`. Heavy `CONFIG_OF_ADDRESS` split and `CONFIG_ARM_AMBA` path.
- Dependencies/integration: uses OF address/resource APIs, MSI/domain setup, NUMA node derivation, fw_devlink interaction, reserved-memory special cases, `/firmware` and simple-framebuffer population, and root flags `OF_POPULATED[_BUS]`.
- Risks/study notes: population flags are critical for idempotence and safe dynamic add/remove; bus probing differs from generic populate by strict compatible requirements; default init path has special PPC display logic and x86/EFI framebuffer suppression via `sysfb_disable()`.

## `sources/bpf-next/drivers/of/property.c`
- Purpose: broad property/graph access layer plus OF-backed `fwnode_operations` and supplier-link discovery for fw_devlink.
- Important symbols/config: scalar/array readers (`of_property_read_*`), string helpers, graph walkers (`of_graph_*`), `of_fwnode_ops`, supplier parsers in `of_supplier_bindings[]`, `of_fwnode_add_links()`.
- Dependencies/integration: fronts most common OF property parsing for the rest of the kernel; bridges OF nodes into generic firmware-node consumers; creates supplier links for clocks, power domains, GPIOs, interrupts, graph endpoints, regulators, etc.
- Risks/study notes: boolean-property reads warn if a value exists; array readers uniformly validate size via `of_find_property_value_of_size()`; supplier-link creation is heuristic and property-name driven, so optional-vs-mandatory behavior depends on `fw_devlink_is_strict()` and per-binding flags.

## `sources/bpf-next/drivers/of/resolver.c`
- Purpose: relocates overlay-local phandles and resolves overlay fixups against the live tree before overlay apply.
- Important symbols/config: `live_tree_max_phandle()`, `adjust_overlay_phandles()`, `adjust_local_phandle_references()`, `update_usages_of_a_phandle_reference()`, exported `of_resolve_phandles()`.
- Dependencies/integration: relies on detached overlay trees, live-tree `/__symbols__`, `__fixups__` and `__local_fixups__` overlay conventions, and `devtree_lock` for max-phandle scan.
- Risks/study notes: correctness depends on overlay being detached and symbol tables being present; fixup property encoding is path/property/offset strings, so malformed entries fail hard; phandle adjustment is recursive and rewrites both node fields and `phandle`/`linux,phandle` property payloads.

## `sources/bpf-next/drivers/of/unittest-data/Makefile`
- Purpose: build rules for DT overlay/unittest fixture blobs and build-time static overlay validation.
- Important symbols/config: `obj-y += testcases.dtbo.o`; many overlay objects under `CONFIG_OF_OVERLAY`; `DTC_FLAGS_* += -@` to emit `__symbols__`; warning suppressions for intentionally malformed tests; `static_test_{1,2}-dtbs` plus `fdtoverlay`-driven build-time application.
- Dependencies/integration: feeds KUnit/unittest overlay coverage by compiling known-good and intentionally bad `.dtbo` artifacts; static tests verify a subset of overlays can apply at build time even if runtime unittest is not executed.
- Risks/study notes: explicitly excludes known-bad overlays from static apply lists so kernel builds do not fail; warning suppressions indicate some fixture DTS files intentionally violate normal DT checks.
