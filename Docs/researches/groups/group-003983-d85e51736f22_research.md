## `sources/bpf-next/lib/test_context-analysis.c`
- Purpose: compile-only coverage for Clang context/thread-safety analysis on common kernel locking/RCU helpers; it exists to prove annotations and guard macros do not trigger false positives.
- Important symbols: `test_common_helpers()`, `TEST_SPINLOCK_COMMON(...)`, `TEST_OP_RW/RO`, many `test_*` functions for `spinlock`, `rwlock`, `mutex`, `seqlock`, `rwsem`, `RCU`, `SRCU`, `local_lock`, `ww_mutex`, and per-cpu lock patterns. The guarded fields use annotations like `__guarded_by`, `__pt_guarded_by`, `__rcu_guarded`.
- Dependencies/config: relies on kernel lock APIs plus context-analysis-specific macros such as `guard(...)`, `scoped_cond_guard(...)`, `lockdep_assert_*`, `context_unsafe(...)`, `__must_hold_shared(...)`; no runtime behavior is expected.
- Integration role: regression suite for compiler/annotation infrastructure under `lib/`; macro expansion is the core mechanism, so changes to lock helper APIs or annotations should be reflected here.
- Risks/study notes: comments explicitly note false negatives around `__bitlock`; tests only validate compilation, not runtime locking correctness. Study the `TEST_SPINLOCK_COMMON` generator first since it defines most of the file’s structure.

## `sources/bpf-next/lib/test_debug_virtual.c`
- Purpose: tiny module for `CONFIG_DEBUG_VIRTUAL` testing by calling `virt_to_phys()` on a vmalloc-range VA and on a slab allocation, then logging results.
- Important symbols: global `foo`, `test_debug_virtual_init()`, `test_debug_virtual_exit()`, `module_init/module_exit`.
- Dependencies/config: `virt_to_phys`, `VMALLOC_START`, `kzalloc_obj`, `kfree`; optional MIPS include is gated by `CONFIG_MIPS`.
- Integration role: loadable smoke test for virtual/physical address debug instrumentation.
- Risks/study notes: deliberately probes `VMALLOC_START`; behavior is for debug validation, not normal driver use. Runtime output matters more than data flow.

## `sources/bpf-next/lib/test_dynamic_debug.c`
- Purpose: exercise dynamic debug classmaps and class-based `pr_debug` routing through a dedicated module parameter trigger.
- Important symbols: `param_ops_do_prints`, `DD_SYS_WRAP`, four `DECLARE_DYNDBG_CLASSMAP(...)` instances, enums for disjoint bits/names and level numerics/names, `prdbg(SYM)`, `do_cats()`, `do_levels()`.
- Dependencies/config: depends on kernel dynamic debug support, `param_ops_dyndbg_classes`, module param callbacks, and `__pr_debug_cls`.
- Integration role: self-test module for sysfs-driven dynamic debug class filtering and verbosity handling.
- Risks/study notes: comments document fragile invariants between enum values, class names, and map bases; changing bases can collide in the shared class-id space.

## `sources/bpf-next/lib/test_firmware.c`
- Purpose: full-featured firmware-loader test interface exposing sysfs knobs and a misc device for sync, async, batched, partial, platform, and upload-path firmware exercises.
- Important symbols: global `test_fw_mutex`, `test_firmware`, `test_fw_config`, `struct test_config`, `struct test_batched_req`, `struct test_firmware_upload`; many `DEVICE_ATTR_*` nodes (`config_*`, `trigger_*`, `upload_*`, `read_firmware`, `test_result`); worker paths `test_fw_run_batch_request()`, `trigger_batched_cb()`, upload ops `upload_test_ops`.
- Dependencies/config: firmware core APIs (`request_firmware*`, `release_firmware`, `firmware_request_platform`, `firmware_upload_register`), miscdevice/sysfs, kthreads/completions, optional `CONFIG_EFI_EMBEDDED_FIRMWARE`.
- Integration role: canonical in-kernel firmware-loader exerciser, letting selftests or operators drive many loader edge cases without a real device driver.
- Risks/study notes: shared state is heavily mutex-protected, but async callbacks touch globals and test result aggregation is intentionally coarse. `upload_lookup_name()` uses prefix matching via `strncmp(name, tst->name, strlen(tst->name))`, so newline-terminated sysfs input and prefix collisions are worth noticing. Read this file as two subsystems: firmware request tests and firmware upload emulation.

## `sources/bpf-next/lib/test_fortify/Makefile`
- Purpose: Kbuild recipe for compile-time FORTIFY negative tests, generating per-case `.log` files and aggregating them into `test_fortify.log`.
- Important symbols/config: `ccflags-y := $(call cc-disable-warning,fortify-source)`, `cmd_test_fortify`, pattern rule for `$(obj)/%.log`, `logs = ... $(wildcard $(src)/*-*.c)`, `always-y += test_fortify.log`, `KASAN_SANITIZE := y`.
- Dependencies/config: drives `test_fortify.sh`, compiler, `nm`, and Kbuild’s `if_changed_dep`.
- Integration role: build-time harness that expects the companion C files to fail or emit specific fortify diagnostics.
- Risks/study notes: `KASAN_SANITIZE := y` is a compatibility workaround because some arches otherwise define `__NO_FORTIFY`; test enumeration is filename-driven.

## `sources/bpf-next/lib/test_fortify/read_overflow-memchr.c`
- Purpose: one-case fortify test for out-of-bounds read detection in `memchr`.
- Important symbols: `TEST` macro expands to `memchr(small, 0x7A, sizeof(small) + 1)`.
- Dependencies/config: includes `test_fortify.h`, which supplies the arrays and `do_fortify_tests()`.
- Integration role: per-file input consumed by the Makefile/shell harness.
- Risks/study notes: expected result is compile-time warning or unresolved fortify helper symbol, not runtime execution.

## `sources/bpf-next/lib/test_fortify/read_overflow-memchr_inv.c`
- Purpose: fortify negative test for `memchr_inv` reading one byte past `small`.
- Important symbols: `TEST` uses `memchr_inv(small, 0x7A, sizeof(small) + 1)`.
- Dependencies/config: entirely mediated by `test_fortify.h`.
- Integration role: specialized testcase for the `memchr_inv` wrapper.
- Risks/study notes: same harness semantics as the other fortify cases; file naming encodes expected helper/warning selection.

## `sources/bpf-next/lib/test_fortify/read_overflow-memcmp.c`
- Purpose: fortify negative test for `memcmp` reading beyond the first argument’s object size.
- Important symbols: `TEST` is `memcmp(small, large, sizeof(small) + 1)`.
- Dependencies/config: shared fortify fixture from `test_fortify.h`.
- Integration role: verifies read-side object-size tracking on the first operand.
- Risks/study notes: compare with `read_overflow2-memcmp.c`, which flips the too-small operand to the second parameter.

## `sources/bpf-next/lib/test_fortify/read_overflow-memscan.c`
- Purpose: fortify read-overflow testcase for `memscan`.
- Important symbols: `TEST` is `memscan(small, 0x7A, sizeof(small) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: covers another scanning API routed through fortify checks.
- Risks/study notes: behavior is only meaningful through compiler instrumentation, not at runtime.

## `sources/bpf-next/lib/test_fortify/read_overflow2-memcmp.c`
- Purpose: second-operand `memcmp` read-overflow testcase.
- Important symbols: `TEST` is `memcmp(large, small, sizeof(small) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: ensures fortify catches too-large length even when the smaller object is not the first argument.
- Risks/study notes: useful paired reading with the first `memcmp` test to understand argument-sensitive diagnostics.

## `sources/bpf-next/lib/test_fortify/read_overflow2-memcpy.c`
- Purpose: fortify testcase for reading past `instance.buf` into `large` via `memcpy`.
- Important symbols: `TEST` is `memcpy(large, instance.buf, sizeof(large))`.
- Dependencies/config: `instance` comes from `test_fortify.h`; source field is only `__BUF_SMALL`.
- Integration role: read-overflow check on source object/field bounds.
- Risks/study notes: destination is large enough, so the interesting condition is purely source-size analysis.

## `sources/bpf-next/lib/test_fortify/read_overflow2-memmove.c`
- Purpose: source-side fortify read-overflow testcase for `memmove`.
- Important symbols: `TEST` is `memmove(large, instance.buf, sizeof(large))`.
- Dependencies/config: `test_fortify.h`.
- Integration role: mirrors the `memcpy` read-overflow case for the overlapping-copy API.
- Risks/study notes: same shape as the previous file; useful for checking wrapper parity.

## `sources/bpf-next/lib/test_fortify/read_overflow2_field-memcpy.c`
- Purpose: field-bounds read-overflow testcase for `memcpy`.
- Important symbols: `TEST` is `memcpy(large, instance.buf, sizeof(instance.buf) + 1)`.
- Dependencies/config: `instance.buf` from `struct fortify_object`.
- Integration role: checks diagnostics specifically mention field overflow, not just whole-object overflow.
- Risks/study notes: intended to hit `__read_overflow_field`-style paths.

## `sources/bpf-next/lib/test_fortify/read_overflow2_field-memmove.c`
- Purpose: field-bounds read-overflow testcase for `memmove`.
- Important symbols: `TEST` is `memmove(large, instance.buf, sizeof(instance.buf) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: complements the field `memcpy` case for another API surface.
- Risks/study notes: another field-specific detection case; naming convention matters to the shell harness.

## `sources/bpf-next/lib/test_fortify/test_fortify.h`
- Purpose: shared fixture for all fortify compile tests, defining common objects and a `do_fortify_tests()` function that executes a file-provided `TEST` macro.
- Important symbols: `__BUF_SMALL`, `__BUF_LARGE`, `struct fortify_object`, literals `LITERAL_SMALL/LARGE`, global buffers `small`, `large`, `instance`, `size`, and `do_fortify_tests()`.
- Dependencies/config: includes `linux/string.h`, `slab.h`, `printk.h`; expects each testcase file to define `TEST` before inclusion.
- Integration role: centralizes object sizes so individual test files can stay one-line small and still compile into standalone translation units.
- Risks/study notes: globals are not `static`, but each test is built separately so ODR/link collisions are irrelevant here. The core trick is macro injection plus known-sized objects.

## `sources/bpf-next/lib/test_fortify/test_fortify.sh`
- Purpose: build harness that treats each fortify testcase as “should warn/fail,” then validates either compiler diagnostics or unresolved fortify helper symbols with `nm`.
- Important symbols/config: derives `FILE`, `FUNC`, and expected symbol `WANT="__${FILE%%-*}"`; uses `LANG=C`; success path logs `ok: ...`; failure path records missing warning/symbol.
- Dependencies/config: shell, compiler, `nm`, regex matching of GCC/Clang error text, temp-file cleanup via `trap`.
- Integration role: the Makefile’s executor for all fortify negative tests.
- Risks/study notes: intentionally tolerant of compiler differences by accepting either build failure with warning text or successful compile with unresolved fortify helper. Filename conventions directly drive expected symbol names.

## `sources/bpf-next/lib/test_fortify/write_overflow-memcpy.c`
- Purpose: fortify write-overflow testcase for `memcpy` into `instance.buf`.
- Important symbols: `TEST` is `memcpy(instance.buf, large_src, sizeof(large_src))`.
- Dependencies/config: `large_src` and `instance.buf` from `test_fortify.h`.
- Integration role: write-side whole-object overflow check.
- Risks/study notes: the overflow is obvious at compile time because source literal-backed array size exceeds destination field size.

## `sources/bpf-next/lib/test_fortify/write_overflow-memmove.c`
- Purpose: fortify write-overflow testcase for `memmove`.
- Important symbols: `TEST` is `memmove(instance.buf, large_src, sizeof(large_src))`.
- Dependencies/config: `test_fortify.h`.
- Integration role: parity case for move semantics.
- Risks/study notes: same object-size scenario as the `memcpy` variant.

## `sources/bpf-next/lib/test_fortify/write_overflow-memset.c`
- Purpose: fortify write-overflow testcase for `memset`.
- Important symbols: `TEST` is `memset(instance.buf, 0x5A, sizeof(large_src))`.
- Dependencies/config: destination is the small field inside `instance`.
- Integration role: exercises non-copy API fortify diagnostics.
- Risks/study notes: useful because no source object is involved; only destination bounds matter.

## `sources/bpf-next/lib/test_fortify/write_overflow-strcpy-lit.c`
- Purpose: fortify testcase for `strcpy` with a too-large string literal.
- Important symbols: `TEST` is `strcpy(small, LITERAL_LARGE)`.
- Dependencies/config: literal constants from `test_fortify.h`.
- Integration role: covers constant-string overflow detection.
- Risks/study notes: distinct from array-source `strcpy` because the compiler can reason directly about literal length.

## `sources/bpf-next/lib/test_fortify/write_overflow-strcpy.c`
- Purpose: fortify testcase for `strcpy` from oversized array source into `small`.
- Important symbols: `TEST` is `strcpy(small, large_src)`.
- Dependencies/config: `small` and `large_src` from `test_fortify.h`.
- Integration role: string-copy overflow with non-literal source object.
- Risks/study notes: pairs with the literal case to check both constant-propagation and object-size analysis.

## `sources/bpf-next/lib/test_fortify/write_overflow-strncpy-src.c`
- Purpose: fortify testcase for `strncpy` overflowing `small` via explicit length.
- Important symbols: `TEST` is `strncpy(small, large_src, sizeof(small) + 1)`.
- Dependencies/config: shared fixture only.
- Integration role: length-driven overflow case on plain array destination.
- Risks/study notes: unlike `strcpy`, the overflow comes from the third argument, not source NUL termination.

## `sources/bpf-next/lib/test_fortify/write_overflow-strncpy.c`
- Purpose: fortify testcase for `strncpy` overflowing struct field destination.
- Important symbols: `TEST` is `strncpy(instance.buf, large_src, sizeof(instance.buf) + 1)`.
- Dependencies/config: `instance.buf` in `test_fortify.h`.
- Integration role: field-aware write overflow coverage for bounded string copy.
- Risks/study notes: intended to trigger field-specific helper/warning paths.

## `sources/bpf-next/lib/test_fortify/write_overflow-strscpy.c`
- Purpose: fortify testcase for `strscpy` with an invalid destination length.
- Important symbols: `TEST` is `strscpy(instance.buf, large_src, sizeof(instance.buf) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: validates fortify integration for the kernel-preferred string API too.
- Risks/study notes: especially relevant because `strscpy` is meant to be safer; the test confirms fortify still rejects impossible sizes.

## `sources/bpf-next/lib/test_fortify/write_overflow_field-memcpy.c`
- Purpose: field-overflow testcase for `memcpy` writing one byte beyond `instance.buf`.
- Important symbols: `TEST` is `memcpy(instance.buf, large, sizeof(instance.buf) + 1)`.
- Dependencies/config: uses `large` as adequately sized source and `instance.buf` as too-small destination.
- Integration role: distinguishes field-overflow diagnostics from whole-object checks.
- Risks/study notes: source is intentionally non-problematic so only destination field size is under test.

## `sources/bpf-next/lib/test_fortify/write_overflow_field-memmove.c`
- Purpose: field-overflow testcase for `memmove`.
- Important symbols: `TEST` is `memmove(instance.buf, large, sizeof(instance.buf) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: same detection goal as the `memcpy` field case.
- Risks/study notes: another parity test across memory APIs.

## `sources/bpf-next/lib/test_fortify/write_overflow_field-memset.c`
- Purpose: field-overflow testcase for `memset`.
- Important symbols: `TEST` is `memset(instance.buf, 0x42, sizeof(instance.buf) + 1)`.
- Dependencies/config: no source buffer involved; bound comes solely from the field.
- Integration role: destination-field fortify coverage for fill operations.
- Risks/study notes: expected warning path is field-specific.

## `sources/bpf-next/lib/test_fpu.h`
- Purpose: minimal interface header for the floating-point selftest.
- Important symbols: declaration `int test_fpu(void);`.
- Dependencies/config: include guard `_LIB_TEST_FPU_H`.
- Integration role: shared ABI between the glue module and architecture-neutral FP implementation.
- Risks/study notes: intentionally tiny; the interesting semantics live in the implementation and debugfs wrapper.

## `sources/bpf-next/lib/test_fpu_glue.c`
- Purpose: debugfs-facing kernel module that brackets `test_fpu()` with `kernel_fpu_begin()/end()` and exposes it as a read-only selftest.
- Important symbols: `test_fpu_get()`, `DEFINE_DEBUGFS_ATTRIBUTE(test_fpu_fops, ...)`, `selftest_dir`, `test_fpu_init()`, `test_fpu_exit()`.
- Dependencies/config: `debugfs`, `linux/fpu.h`, `kernel_fpu_available()`, imported `test_fpu()`.
- Integration role: runtime harness validating that kernel FPU state management survives userland-modified FP control state.
- Risks/study notes: `debugfs_create_file_unsafe()` is acceptable here because this is a test helper; the read returns `"1\n"` even though status comes from the function return code.

## `sources/bpf-next/lib/test_fpu_impl.c`
- Purpose: actual floating-point correctness test checking rounding mode and denormal handling.
- Important symbols: `test_fpu()`, volatile doubles `a`..`g`, final condition `d > a && e > a && g > a`.
- Dependencies/config: only `-EINVAL` from `linux/errno.h` plus the header declaration.
- Integration role: architecture-neutral FP workload used by the glue module.
- Risks/study notes: uses `volatile` explicitly to prevent optimization; failure indicates FP environment/state setup issues rather than pure arithmetic bugs.

## `sources/bpf-next/lib/test_free_pages.c`
- Purpose: stress test ensuring `free_pages()` does not leak pages when speculative references exist.
- Important symbols: `test_free_pages(gfp_t)`, loop of one million iterations, `m_in()` init, `m_ex()` empty exit.
- Dependencies/config: page allocator APIs `__get_free_pages`, `virt_to_page`, `get_page`, `free_pages`, `put_page`.
- Integration role: targeted MM regression module for page reference/freeing behavior.
- Risks/study notes: heavy runtime cost by design; no error handling around allocation failure, so it assumes the test environment can sustain the loop.

## `sources/bpf-next/lib/test_hexdump.c`
- Purpose: randomized selftest for `hex_dump_to_buffer()` formatting and truncation behavior across rowsizes, groupsizes, ASCII mode, and output buffer lengths.
- Important symbols: reference data arrays `data_b`, `data_a`, expected string tables `test_data_*`, `test_hexdump_prepare_test()`, `test_hexdump()`, `test_hexdump_overflow()`, counters `total_tests` and `failed_tests`.
- Dependencies/config: `hex_dump_to_buffer`, random helpers, endian config via `CONFIG_CPU_BIG_ENDIAN`.
- Integration role: deterministic/reference-based unit test module for `lib/hexdump.c`.
- Risks/study notes: randomized input lengths mean coverage varies per load, but expected output is computed consistently. Overflow testing validates both returned length and sentinel-preserved tail bytes.

## `sources/bpf-next/lib/test_hmm.c`
- Purpose: major HMM test driver exposing a char device that mirrors a process address space, faults pages into a simulated device page table, migrates pages between system and device memory, takes snapshots, and tests exclusivity/device-private or coherent memory.
- Important symbols: core structs `dmirror`, `dmirror_device`, `dmirror_chunk`, `dmirror_bounce`, `dmirror_interval`; IOCTL handlers in `dmirror_fops_unlocked_ioctl()` for `HMM_DMIRROR_*`; memory management paths like `dmirror_fault()`, `dmirror_read/write()`, `dmirror_migrate_to_device/system()`, `dmirror_exclusive()`, snapshot logic, dev_pagemap ops `dmirror_devmem_ops`.
- Dependencies/config: deep integration with `hmm_range_fault`, `mmu_interval_notifier`, `migrate_vma_*`, `dev_pagemap`, `memremap_pages`, zone-device pages, char-device core, and UAPI from `test_hmm_uapi.h`; optional coherent-memory mode is enabled by module params `spm_addr_dev0/1`.
- Integration role: kernel-side reference tester for HMM migration/faulting semantics, including simulated device memory allocation and on-demand migration back to RAM.
- Risks/study notes: this file is concurrency- and lifetime-heavy. The XArray stores raw page pointers without refs and relies on notifier invalidation to keep them fresh. Large-folio handling, fallback from compound to base pages, and dual use of `zone_device_data` are the key design points to study first.

## `sources/bpf-next/lib/test_hmm_uapi.h`
- Purpose: userspace-visible ioctl contract for the HMM dmirror test driver.
- Important symbols: `struct hmm_dmirror_cmd`, ioctl numbers `HMM_DMIRROR_READ` through `HMM_DMIRROR_FLAGS`, flag `HMM_DMIRROR_FLAG_FAIL_ALLOC`, permission/status enums `HMM_DMIRROR_PROT_*`, memory type enums `HMM_DMIRROR_MEMORY_DEVICE_*`.
- Dependencies/config: standard `_IOWR` ioctl encoding, Linux types.
- Integration role: shared ABI between userspace selftests and `test_hmm.c`.
- Risks/study notes: `npages` is reused as payload for `HMM_DMIRROR_FLAGS`; snapshot results are per-page bytes stored at `cmd.ptr`, not copied into the struct.

## `sources/bpf-next/lib/test_ida.c`
- Purpose: in-kernel regression suite for the IDA allocator API.
- Important symbols: counters `tests_run/tests_passed`, `IDA_BUG_ON`, scenario helpers `ida_check_alloc/destroy/leaf/max/conv/bad_free/find_first`, global `DEFINE_IDA(ida)`, `ida_checks()` init.
- Dependencies/config: `linux/idr.h` APIs such as `ida_alloc`, `ida_alloc_min`, `ida_free`, `ida_destroy`, `ida_exists`, `ida_find_first_range`.
- Integration role: validates allocator semantics, edge conditions, max-ID handling, bad frees, and empty-state invariants.
- Risks/study notes: final return logic is inverted-looking: it returns `0` when not all tests pass and `-EINVAL` when they do, matching “module load as test result” style rather than normal success semantics. Warnings from intentional bad frees are explicitly expected.

## `sources/bpf-next/lib/test_kho.c`
- Purpose: test module for Kexec Handover (KHO) persistence by generating random folio-backed data, preserving it across handover, serializing metadata into an FDT subtree, then restoring and checksum-validating it on the next boot.
- Important symbols: `struct kho_test_state`, `kho_test_preserve_data()`, `kho_test_prepare_fdt()`, `kho_test_generate_data()`, `kho_test_save()`, `kho_test_restore_data()`, `kho_test_restore()`, module param `max_mem`.
- Dependencies/config: KHO core APIs (`kho_preserve_*`, `kho_restore_*`, `kho_add_subtree`, `kho_retrieve_subtree`, `kho_remove_subtree`), libfdt, checksum API, folio/vmalloc allocators.
- Integration role: end-to-end validation that preserved memory and vmalloc metadata survive handover and are discoverable through a named FDT subtree.
- Risks/study notes: cleanup assumes save-mode state exists; if restore path returns early, exit behavior depends on how the module is used. The stored `folios_info` encodes physical address plus order in low bits.

## `sources/bpf-next/lib/test_kmod.c`
- Purpose: configurable misc-device-based stress driver for kernel module loading paths, especially `request_module()` and `get_fs_type()` under multi-threaded pressure.
- Important symbols: `enum kmod_test_case`, `struct test_config`, `struct kmod_test_device`, `struct kmod_test_device_info`; execution paths `run_request()`, `try_requests()`, `tally_up_work()`, sysfs attributes `trigger_config`, `config_*`, `test_result`; registration helpers for multiple misc devices.
- Dependencies/config: kthreads, module loader API, filesystem type lookup, miscdevice/sysfs, module params `force_init_test`, `start_driver`, `start_test_fs`.
- Integration role: driver-side backend for `tools/testing/selftests/kmod/kmod.sh`, allowing userspace to configure thread counts and trigger concurrent module loads.
- Risks/study notes: completion `kthreads_done` is reused across runs without explicit reinit in the shown code, so correctness depends on completion semantics after previous runs. `test_kmod_put_module()` sets `need_mod_put = true` even after putting, which reads like a bug or at least confusing bookkeeping.

## `sources/bpf-next/lib/test_lockup.c`
- Purpose: parameterized module that deliberately creates lockups, sleeps under selected states, disables IRQ/preemption/softirq, grabs various locks, allocates pages, and can fan work out to all CPUs to exercise watchdogs and stall detectors.
- Important symbols: many module params (`time_*`, `cooldown_*`, `iterations`, `all_cpus`, `state`, `disable_irq`, `lock_*`, file-lock options, allocation options); runtime helpers `test_lock()`, `test_unlock()`, `test_wait()`, `test_lockup()`, `test_work_fn()`, validation helpers `test_kernel_ptr()` and `test_magic()`.
- Dependencies/config: scheduling, watchdog touch helpers, lock primitives, file/inode/sb internals, workqueues, page allocator, optional debug magic checks under `CONFIG_DEBUG_SPINLOCK` and `CONFIG_PREEMPT_RT`.
- Integration role: operator/selftest tool for provoking soft lockups, hard lockups, RCU stalls, lock contention, and lock-wait measurements under tightly controlled conditions.
- Risks/study notes: intentionally dangerous module. It refuses some sleep-in-atomic combinations, but many parameters can still deadlock or stall the system. The return value `-EAGAIN` on “successful” completion is deliberate so the module does not remain loaded.
