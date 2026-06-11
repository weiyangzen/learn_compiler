## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is part of a libabigail ABI corpus XML file used by tests under `test-diff-suppr`. It records DWARF-derived ABI metadata for an ARM64 Linux kernel build: type declarations, struct/union layouts, enum values, typedefs, pointer/function types, variables, and exported/global function declarations. The visible XML is data, not executable code.

Important visible ABI areas:

- Block/storage types: `request_queue`, `queue_limits`, `blk_zoned_model`, `bsg_class_device`, `bsg_ops`, `sg_io_v4`, `bio_set`, `mempool_s`, `bvec_iter`, `bio_issue`.
- Perf/tracing types: `perf_event_context`, `pmu`, `perf_cpu_context`, `perf_event`, `perf_event_attr`, `hw_perf_event`, `perf_sample_data`, `trace_event_call`, `trace_event_class`, `trace_event`, `trace_iterator`, `ftrace_ops`.
- ARM64 register and breakpoint ABI: `arch_hw_breakpoint`, `arch_hw_breakpoint_ctrl`, `pt_regs`, `user_pt_regs`.
- ARM64 exported/kernel functions and variables:
  - `task_user_regset_view`
  - `save_stack_trace_regs`, `save_stack_trace_tsk`, `save_stack_trace`
  - `profile_pc`
  - `__memcpy_fromio`, `__memcpy_toio`, `__memset_io`
  - `return_address`
  - `cpu_set_feature`, `cpu_have_feature`
  - `cache_line_size`
  - `pfn_valid`
  - `__cpu_copy_user_page`, `__cpu_clear_user_page`
  - `__sync_icache_dcache`, `flush_dcache_page`
  - `__ioremap`, `iounmap`, `ioremap_cache`
  - `phys_mem_access_prot`
  - `ce_aes_expandkey`, `ce_aes_setkey`
  - `sort_r`, `sort`
  - globals such as `cpu_hwcap_keys`, `arm64_const_caps_ready`, `cpu_hwcaps`, `cpu_number`, `pv_ops`, `memstart_addr`, `physvirt_offset`, `vmemmap`, `vabits_actual`, `kimage_voffset`, `empty_zero_page`.

Dependencies are expressed as `type-id-*` references rather than includes. The XML ties declarations back to original filepaths such as `include/linux/perf_event.h`, `include/uapi/linux/perf_event.h`, `arch/arm64/kernel/*.c`, `arch/arm64/mm/*.c`, `arch/arm64/crypto/aes-ce-glue.c`, and `lib/sort.c`. These references are essential for libabigail’s type graph and ABI comparison.

Integration role: this file is likely a golden ABI input for suppression/diff tests. The test harness can compare this ABI graph against another ABI XML and verify whether expected differences are reported or suppressed. Layout offsets, sizes, enum values, symbol names, and function signatures are the meaningful payload.

Risks and fragility:

- Struct layout metadata is highly sensitive: any changed `size-in-bits`, `layout-offset-in-bits`, field type, bitfield offset, enum value, or pointer/function type can alter diff results.
- Anonymous unions/structs and reused generated names like `__anonymous_union__` are order-sensitive and can be hard to review manually.
- Type IDs are internal graph links; editing one declaration without updating all references can corrupt the ABI corpus.
- This chunk starts and ends mid-file, so XML validity and surrounding context cannot be verified from the excerpt alone.

Study notes: read this as serialized ABI evidence, not as hand-authored kernel source. The main review targets are exported symbols, function signatures, public/UAPI structs such as `sg_io_v4` and `perf_event_attr`, and layout-heavy kernel structs where suppression rules may intentionally ignore or flag differences.
