## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu.c`
- Purpose: common MMU orchestration layer. It selects DR vs HR page-table backends, chooses DRAM vs host MMU properties, provides shared map/unmap wrappers, VA→PA translation, cache invalidation, prefetch workqueue handling, and shared HOP/page-table allocation helpers.
- Important symbols: `hl_mmu_init/fini`, `hl_mmu_ctx_init/fini`, `hl_mmu_map_page`, `hl_mmu_unmap_page`, `hl_mmu_map_contiguous`, `hl_mmu_unmap_contiguous`, `hl_mmu_get_tlb_info`, `hl_mmu_va_to_pa`, `hl_mmu_if_set_funcs`, plus the `hl_mmu_hr_*` and `hl_mmu_dr_*` helper families.
- Dependencies/config: heavily driven by `hdev->asic_prop.{dmmu,pmmu,pmmu_huge}`, `hdev->mmu_func[]`, and `hdev->asic_funcs` callbacks (`scramble_addr`, `descramble_addr`, `read_pte`, `write_pte`, invalidate/prefetch hooks, coherent DMA alloc/free). Tracepoints are emitted for map/unmap and ELBI-related flows elsewhere.
- Integration role: this is the stable dispatch surface used by the rest of the driver; ASIC-specific MMU implementations only fill `mmu_func[]` and `asic_funcs`, while this file manages locking (`mmu_lock`), page splitting, cleanup, and shared data-path conventions.
- Risks: `hl_mmu_ctx_init()`’s HR-init failure path calls DR `fini(hdev)` instead of DR `ctx_fini(ctx)`, which looks like mismatched cleanup. `hl_mmu_get_funcs()` ignores `is_dram_addr`, so backend choice is residency-only. `hl_mmu_map_page()` logs critical misalignment but does not abort. Contiguous map/unmap wrappers only accept ranges fully contained in one MMU region.
- Study notes: follow `pgt_info` lifetime separately for HR and DR helpers; `hl_mmu_pa_page_with_offset()` contains special handling for non-power-of-two DRAM page sizes, which is one of the more architecture-sensitive paths.

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v1.c`
- Purpose: MMU v1 implementation for older ASICs, using device-resident page tables plus a special DRAM default-page mapping scheme.
- Important symbols: `dram_default_mapping_init/fini`, `hl_mmu_v1_map`, `hl_mmu_v1_unmap`, `hl_mmu_v1_get_tlb_info`, `hl_mmu_v1_set_funcs`, and the local `get_hop_pte_addr()`.
- Dependencies/config: relies on DR helpers from `mmu.c` (`hl_mmu_dr_*`), hop constants/macros from `mmu_general.h`, and DRAM defaults from `asic_prop` such as `dram_supports_virtual_memory`, `dram_default_page_mapping`, `mmu_dram_default_page_addr`, and `dram_page_size`.
- Integration role: registered by `hl_mmu_if_set_funcs()` for `ASIC_GOYA`, `ASIC_GAUDI`, and `ASIC_GAUDI_SEC`, providing the `MMU_DR_PGT` backend.
- Risks: `swap_in`/`swap_out` are empty stubs. DRAM paths assume huge-page mappings only. Default DRAM mapping is stateful and preallocates hop tables per context; failures must unwind partially created hops correctly. Context finalization warns but force-frees leaked `pgt_info` entries.
- Study notes: the default DRAM mapping path is the file’s key specialization. Unmap does not simply clear final DRAM PTEs when default-page mapping is enabled; it restores the default zero-page PTE instead.

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v2.c`
- Purpose: MMU v2 device-resident backend for newer ASICs, with six-hop architecture support and address scrambling in the DRAM/HMMU path.
- Important symbols: `hl_mmu_v2_map`, `hl_mmu_v2_unmap`, `hl_mmu_v2_get_tlb_info`, `hl_mmu_v2_set_funcs`.
- Dependencies/config: uses `MMU_ARCH_6_HOPS`, `asic_funcs->{scramble_addr,descramble_addr,read_pte}`, `asic_prop.dmmu`, and common DR helpers like `hl_mmu_dr_get_alloc_next_hop_addr()` and `hl_mmu_dr_put_pte()`.
- Integration role: selected for `MMU_DR_PGT` on `ASIC_GAUDI2*` devices. It is the device-resident half of the v2 split; host mappings are expected to use `mmu_v2_hr.c`.
- Risks: explicitly rejects non-DRAM addresses, so misrouting host mappings into this backend is a hard failure. `swap_in`/`swap_out` are empty. Error unwinds free only newly allocated hops, so correctness depends on `hop_new[]` bookkeeping.
- Study notes: this file is simpler than v1 because it has no default DRAM zero-page machinery; the main architecture-specific detail is scrambling and variable “last hop” detection through `last_mask`.

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v2_hr.c`
- Purpose: host-resident MMU v2 backend. It stores HOP tables in coherent host memory managed by a `gen_pool`, keyed by physical HOP address in a per-context hash.
- Important symbols: `hl_mmu_v2_hr_init/fini`, `hl_mmu_v2_hr_ctx_init/fini`, `_hl_mmu_v2_hr_map`, `_hl_mmu_v2_hr_unmap`, `hl_mmu_v2_get_last_hop`, `hl_mmu_v2_hr_get_tlb_mapping_params`, `hl_mmu_v2_hr_set_funcs`.
- Dependencies/config: built on the shared HR helpers in `mmu.c` (`hl_mmu_hr_*`), `gen_pool` allocation, and the `hr_funcs` callback table embedded in `struct hl_mmu_funcs`.
- Integration role: enabled only when `prop->pmmu.host_resident` is true. It handles host PMMU, PMMU-huge, and DRAM mappings through one host-resident implementation.
- Risks: `swap_in`/`swap_out` are empty. The code uses `asic_prop.pmmu.hop_table_size` for PTE virtual-address translation and cleanup even when working with DRAM or huge PMMU, so it assumes all HR HOP table sizes match. `hl_mmu_v2_get_last_hop()` depends on `hop_shifts[]` ordering and zero-shift entries being interpreted correctly.
- Study notes: this is the main bridge between the common MMU dispatcher and HR page-table storage. The `hr_funcs` subtable is essential for walking, allocating, and freeing HOP metadata.

## `sources/bpf-next/drivers/accel/habanalabs/common/pci/Makefile`
- Purpose: declares the common PCI compilation unit list with `HL_COMMON_PCI_FILES := common/pci/pci.o`.
- Integration role: feeds a higher-level Kbuild aggregation step; this file is purely build wiring.
- Study notes: there is only one common PCI object in this subset, so `pci.c` is the entire shared PCI implementation here.

## `sources/bpf-next/drivers/accel/habanalabs/common/pci/pci.c`
- Purpose: shared PCI transport layer for BAR mapping, ELBI register access, iATU programming, inbound/outbound region setup, and device-level PCI bring-up/teardown.
- Important symbols: `hl_pci_bars_map`, `hl_pci_elbi_read`, `hl_pci_iatu_write`, `hl_pci_set_inbound_region`, `hl_pci_set_outbound_region`, `hl_get_pci_memory_region`, `hl_pci_init`, `hl_pci_fini`.
- Dependencies/config: Linux PCI APIs, `hw_ip/pci/pci_general.h` register definitions, tracepoints, `asic_prop` DBI/iATU addresses and DMA mask, and `asic_funcs->{pci_bars_map,init_iatu}`.
- Integration role: this is the shared low-level PCI initialization path used before most device interaction; it sets DMA masks, maps BARs, and programs address translation windows.
- Risks: BAR handling assumes three 64-bit BARs at indices `0/2/4`. ELBI operations are polling loops with timeout and sleep; failures degrade to generic `-EIO`. `hl_pci_set_inbound_region()` and `hl_pci_set_outbound_region()` aggregate return codes with `rc |= ...`, which preserves failure but hides the first failing write. The aux DBI-window restore/write is intentionally best-effort under secure firmware.
- Study notes: if tracing data paths, ELBI read/write tracepoints are the visibility hooks; if debugging DMA addressing, `hl_get_pci_memory_region()` and iATU region setup are the first places to inspect.

## `sources/bpf-next/drivers/accel/habanalabs/common/security.c`
- Purpose: common protection-bit and “special block” security support. It computes which block/register bits to unprotect, writes protection arrays into hardware, acknowledges PB/global security violations, and provides a generic iterator over ASIC-defined special blocks.
- Important symbols: `hl_unsecure_register`, `hl_unsecure_registers`, `hl_init_pb*`, `hl_ack_pb*`, `hl_check_for_glbl_errors`, `hl_iterate_special_blocks`, and helpers like `hl_get_pb_block()` and `hl_read_glbl_errors()`.
- Dependencies/config: depends on block layout constants/macros (`HL_BLOCK_SIZE`, `HL_BLOCK_GLBL_*`, `UNSET_GLBL_SEC_BIT`, `RREG32/WREG32`), ASIC hooks like `pb_print_security_errors`, and per-ASIC metadata in `asic_prop.special_blocks` and `skip_special_blocks_cfg`.
- Integration role: this is the generic engine behind ASIC-specific security/protbits tables. ASIC code supplies block metadata, ranges, masks, and optional skip hooks; this file applies them.
- Risks: `hl_unsecure_register_range()` resolves the block from the range start only, so a range spanning multiple protection blocks would misbehave or fail. `hl_init_pb_ranges_single_dcore()` ignores the return value from `hl_unsecure_registers_range()` and always returns `0`. `hl_read_glbl_errors()` assumes `glbl_err_max_cause_num` stays within the static `hl_glbl_error_cause[]` table.
- Study notes: the special-block iterator is the reusable core. For any ASIC-specific security file, look first at the metadata it feeds into `hl_iterate_special_blocks()` and the PB init helpers here.

## `sources/bpf-next/drivers/accel/habanalabs/common/security.h`
- Purpose: header for the common security/protection-bit subsystem and the special-block iterator ABI.
- Important symbols/config: register offsets/masks (`HL_GLBL_ERR_*`), `struct hl_special_block_info`, `struct hl_automated_pb_cfg`, `struct hl_special_blocks_cfg`, `struct hl_skip_blocks_cfg`, `struct iterate_special_ctx`, and declarations for `hl_iterate_special_blocks()` and `hl_check_for_glbl_errors()`.
- Dependencies: intended to pair with ASIC-generated protbits metadata and the implementations in `security.c`.
- Integration role: defines the data contract by which ASIC code describes security-relevant block topology, exclusions, and per-block protection programming.
- Study notes: `hl_special_block_info` is central; it encodes address synthesis across `major/minor/sub_minor` dimensions, and the comments provide the intended naming/topology model.

## `sources/bpf-next/drivers/accel/habanalabs/common/state_dump.c`
- Purpose: builds a textual state dump of sync objects, monitors, and fences into a dynamically resized `vmalloc` buffer, then publishes it through debugfs.
- Important symbols: `hl_format_as_binary`, `hl_snprintf_resize`, `hl_state_dump`, `hl_state_dump_print_syncs`, `hl_state_dump_print_monitors`, `hl_state_dump_print_fences`, plus the name/map lookup helpers.
- Dependencies/config: driven by `hdev->state_dump_specs.props` and `state_dump_specs.funcs` callbacks (`gen_sync_to_engine_map`, `monitor_valid`, `print_single_monitor`, `print_fences_single_engine`), plus hash tables for sync/monitor naming and a debugfs sink `hl_debugfs_set_state_dump()`.
- Integration role: generic formatting/collection layer; ASIC code provides register addresses, counts, and formatting logic through `state_dump_specs`.
- Risks: `hl_snprintf_resize()` performs `*buf + *offset` even when `*buf == NULL`, relying on zero-sized `vsnprintf`; that is a fragile pattern. Several newline-only `hl_snprintf_resize()` calls ignore return codes. The code uses signed `s64` base addresses because some spec offsets may be negative.
- Study notes: sync-to-engine mapping is keyed by sync-object address, not sync ID. This file is mostly glue; the real hardware meaning comes from `state_dump_specs`.

## `sources/bpf-next/drivers/accel/habanalabs/common/sysfs.c`
- Purpose: common sysfs ABI for device metadata, firmware versions, reset controls, power/frequency tuning, EEPROM exposure, and status reporting.
- Important symbols: the `DEVICE_ATTR_*` definitions, `bin_attr_eeprom`, `hl_sysfs_init`, `hl_sysfs_fini`, and helper show/store routines such as `clk_max_freq_mhz_*`, `max_power_*`, `soft_reset_store`, `hard_reset_store`.
- Dependencies/config: `hl_device_operational()`, firmware RPC helpers (`hl_fw_get/set_frequency`, `hl_fw_get/set_max_power`), `hl_device_reset()`, PCI identity from `struct pci_dev`, `asic_funcs->{add_device_attr,get_eeprom_data}`, and `asic_prop` / `cpucp_info` fields.
- Integration role: installs a common attribute group plus optional ASIC-populated clock/VRM groups and an optional inference-reset group.
- Risks: reset store handlers only validate that input parses; any valid integer triggers the reset. `clk_max_freq_mhz_store()` updates the cached value and calls firmware setter but ignores its return code. `eeprom_read_handler()` ignores the read `offset` and always fills `max_size`, which is unusual for `bin_attribute` semantics. `armcp_*` and `cpucp_*` version attributes read the same backing fields in this code.
- Study notes: the attribute set is mostly operational ABI. If reviewing user-visible compatibility, the sysfs filenames and formatting here are the stable surface.

## `sources/bpf-next/drivers/accel/habanalabs/gaudi/Makefile`
- Purpose: declares Gaudi-specific object composition with `HL_GAUDI_FILES := gaudi/gaudi.o gaudi/gaudi_security.o gaudi/gaudi_coresight.o`.
- Integration role: build wiring for the Gaudi subdriver, separating core logic, security support, and coresight support into distinct objects.
- Study notes: in this subset, this file shows that Gaudi security logic lives in a dedicated compilation unit, which likely consumes the common security helpers above.
