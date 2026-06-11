## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is generated libabigail ABI XML test data, apparently the “new” side of a diff-suppression test for PR25128. The visible fragment models a 64-bit C ABI corpus for Android common-mainline kernel objects, using `<abi-instr>` blocks keyed by original source paths.

Important structure:
- ABI metadata: `version='1.0'`, `address-size='64'`, `language='LANG_C89'`.
- Type graph uses `type-id-*` references for structs, enums, typedefs, pointers, qualified types, arrays, and function types.
- Layout-sensitive data appears through `size-in-bits` and `layout-offset-in-bits`.
- Symbol identity is carried by `elf-symbol-id`, `mangled-name`, source `filepath`, `line`, and `column`.

Visible ABI areas:
- IRQ core: `irq_desc`, `irq_common_data`, `irq_data`, `irq_chip`, `irq_domain`, `irq_domain_ops`, `irqaction`, `irq_affinity_notify`, `irq_affinity_desc`.
- IRQ exported functions: `irq_to_desc`, `generic_handle_irq`, `request_threaded_irq`, `free_irq`, `irq_set_chip`, `handle_level_irq`, `irq_domain_add_simple`, `irq_create_mapping`, `irq_domain_set_info`, and many parent-chip/domain helpers.
- RCU/SRCU: `call_rcu`, `synchronize_rcu`, `rcu_barrier`, `call_srcu`, `synchronize_srcu`, `srcu_barrier`, task-RCU helpers.
- DMA: `dma_alloc_attrs`, `dma_free_attrs`, `dma_direct_map_page`, `dma_direct_unmap_page`, `dma_dummy_ops`, `swiotlb_nr_tbl`.
- Time/timer/hrtimer: `jiffies`, `jiffies_to_msecs`, `ns_to_timespec64`, `mod_timer`, `schedule_timeout`, `hrtimer_start_range_ns`, `hrtimer_cancel`.
- Misc kernel facilities: freezer globals/functions, profiling notifier registration, stack trace formatting/saving.

Dependencies are entirely ABI-reference based in this XML: declarations point back to Linux kernel headers and C files under `/ws/android/kernel/aosp/common-mainline/common/...`. Many declarations depend on previously or externally defined `type-id-*` nodes not visible in this chunk, so the fragment is not independently meaningful without the full XML document.

Integration role: this file is test fixture data for libabigail’s ABI diff/suppression machinery. The test likely compares this “new” ABI corpus against another XML input and checks that expected differences are reported or suppressed. The dense symbol/type coverage makes it useful for validating large real-world kernel ABI handling.

Risks and maintenance notes:
- Generated XML is highly fragile: source line numbers, type IDs, bit offsets, and emitted declaration order can change with toolchain, kernel config, or libabigail changes.
- Several structs show members at offsets equal to the declared size, suggesting flexible-array or trailing-member modeling; changes here can easily affect ABI comparison behavior.
- Function pointer-heavy structs like `irq_chip` and `irq_domain_ops` are especially ABI-sensitive because callback signatures are modeled through separate `function-type` nodes.
- This chunk starts and ends mid-document, so do not draw conclusions about document validity, root metadata, or complete type coverage from it alone.

Study notes: focus on how libabigail represents ABI identity separately from source identity: ELF symbols identify exported ABI surface, while source paths and lines provide provenance. For this test data, the important behavior is not executable logic but preservation of type layout, symbol signatures, and cross-reference consistency across a large kernel ABI snapshot.
