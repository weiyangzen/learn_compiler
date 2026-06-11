## `sources/bpf-next/lib/kunit/kunit-test.c`
- Purpose: broad in-tree test suite for KUnit core infrastructure: try/catch, fault handling, managed resources/actions, logging, status transitions, current-test tracking, device helpers, and static stubs.
- Important symbols/configuration: `kunit_try_catch_test_suite`, `kunit_fault_test_suite`, `kunit_resource_test_suite`, `kunit_log_test_suite`, `kunit_status_test_suite`, `kunit_current_test_suite`, `kunit_device_test_suite`, `kunit_stub_test_suite`; gated pieces use `CONFIG_KUNIT_FAULT_TEST`, `IS_BUILTIN(CONFIG_KUNIT_TEST)`, and `CONFIG_KUNIT_DEBUGFS`.
- Dependencies/integration: exercises APIs from `kunit/test.h`, `kunit/device.h`, `kunit/static_stub.h`, internal `string-stream.h`, and `try-catch-impl.h`; `kunit_test_suites(...)` registers everything as a module test bundle.
- Risks/study notes: many tests intentionally mutate `current->kunit_test`, rely on cleanup ordering, and probe error/fault paths; resource/action tests are especially useful for understanding KUnit’s LIFO cleanup and reference semantics.

## `sources/bpf-next/lib/kunit/platform-test.c`
- Purpose: tests KUnit wrappers around `platform_device` / `platform_driver` lifecycle and probe synchronization.
- Important symbols/configuration: `kunit_platform_device_alloc_test`, `kunit_platform_device_add_test`, `kunit_platform_device_add_twice_fails_test`, `kunit_platform_device_add_cleans_up`, `kunit_platform_driver_register_test`, `kunit_platform_device_prepare_wait_for_probe_completes_when_already_probed`; suites `kunit_platform_device_suite` and `kunit_platform_driver_suite`.
- Dependencies/integration: depends on `linux/platform_device.h`, `kunit/platform_device.h`, completions, `bus_find_device()`, and normal platform-bus probe behavior.
- Risks/study notes: cleanup/refcount testing is indirect; the comments explicitly note that refcount underflow cannot be asserted directly, only inferred by device disappearance and absence of crashes.

## `sources/bpf-next/lib/kunit/platform.c`
- Purpose: implements KUnit-managed allocation/registration helpers for platform devices and drivers, including probe-wait plumbing.
- Important symbols/configuration: `kunit_platform_device_alloc()`, `kunit_platform_device_add()`, `kunit_platform_device_prepare_wait_for_probe()`, `kunit_platform_driver_register()`, resource callbacks `kunit_platform_device_alloc_exit` / `kunit_platform_device_add_exit`, notifier `kunit_platform_device_probe_notify`.
- Dependencies/integration: wraps `platform_device_alloc/add/unregister`, `platform_driver_register/unregister`, KUnit resources/actions, and platform-bus notifiers using `BUS_NOTIFY_BOUND_DRIVER`.
- Risks/study notes: `kunit_platform_device_add()` rewrites the resource free hook to avoid double `platform_device_put()` after successful add; that transfer-of-ownership logic is the core subtlety here. Notifier registration is not checked for failure in this file.

## `sources/bpf-next/lib/kunit/resource.c`
- Purpose: core KUnit managed-resource implementation plus deferred action helpers built on top of the same resource list.
- Important symbols/configuration: `__kunit_add_resource()`, `kunit_remove_resource()`, `kunit_destroy_resource()`, `kunit_add_action()`, `kunit_add_action_or_reset()`, `kunit_remove_action()`, `kunit_release_action()`, internal `struct kunit_action_ctx`.
- Dependencies/integration: uses `kref`, test-local resource lists protected by `test->lock`, and `kunit_find_resource()` from the wider KUnit API.
- Risks/study notes: action removal works by nulling `res->free` before removal, so the callback is skipped; release runs the callback immediately by dropping the final reference. Matching is `(function, ctx)` pair-based and only removes one matching resource per call.

## `sources/bpf-next/lib/kunit/static_stub.c`
- Purpose: implements KUnit “static stub” redirection by storing per-test `(real_fn_addr, replacement_addr)` mappings as managed resources.
- Important symbols/configuration: `struct kunit_static_stub_ctx`, `__kunit_get_static_stub_address_impl()`, `kunit_deactivate_static_stub()`, `__kunit_activate_static_stub()`.
- Dependencies/integration: built on KUnit resources and used by call sites through `KUNIT_STATIC_STUB_REDIRECT(...)` hooks from `kunit/static_stub.h` / `hooks-impl.h`.
- Risks/study notes: stubs are keyed only by real function address within one `struct kunit`; activating again updates the existing mapping in place, and passing `NULL` replacement is treated as deactivation.

## `sources/bpf-next/lib/kunit/string-stream-test.c`
- Purpose: tests `string_stream` construction, concatenation, auto-newline behavior, managed cleanup, and a simple performance-report path.
- Important symbols/configuration: `string_stream_managed_*`, `string_stream_unmanaged_init_test`, `string_stream_line_add_test`, `string_stream_variable_length_line_test`, `string_stream_append_*`, `string_stream_*newline_test`, `string_stream_performance_test`; test-local stub `string_stream_destroy_stub`.
- Dependencies/integration: uses KUnit actions, KUnit static stubs to intercept `string_stream_destroy()`, `prandom`, `ktime`, and the internal `string-stream.h` API.
- Risks/study notes: resource-free tests explicitly swap `current->kunit_test` so the stub is consulted during cleanup; this is a good guide to how static stubs interact with KUnit-managed teardown.

## `sources/bpf-next/lib/kunit/string-stream.c`
- Purpose: fragment-based string builder used by KUnit logging and assertion formatting.
- Important symbols/configuration: `alloc_string_stream_fragment()`, `string_stream_vadd()`, `string_stream_add()`, `string_stream_clear()`, `string_stream_get_string()`, `string_stream_append()`, `alloc_string_stream()`, `string_stream_destroy()`, `kunit_alloc_string_stream()`, `kunit_free_string_stream()`.
- Dependencies/integration: uses `list_head`, `spinlock_t`, slab allocators, KUnit actions, and static-stub redirection in `string_stream_destroy()`.
- Risks/study notes: `string_stream_append()` calls `string_stream_add(stream, other_content)` and therefore treats concatenated content as a format string; any `%` bytes in `other_content` would be interpreted by `vsnprintf`. Also `stream->length` is read outside the lock in `string_stream_get_string()`.

## `sources/bpf-next/lib/kunit/string-stream.h`
- Purpose: public/internal interface for `string_stream`, including fragment and stream structure layout.
- Important symbols/configuration: `struct string_stream_fragment`, `struct string_stream`, APIs for managed/unmanaged allocation, add/vadd, clear/get/append, `string_stream_destroy()`, and inline `string_stream_set_append_newlines()`.
- Dependencies/integration: relies on kernel `spinlock`, `types`, `stdarg`; included by KUnit internals and tests.
- Risks/study notes: the visible declaration includes `free_string_stream()` but this subset only shows `string_stream_destroy()` / `kunit_free_string_stream()`, so the header surface is wider than the visible implementation.

## `sources/bpf-next/lib/kunit/test.c`
- Purpose: main KUnit runtime: test initialization, execution, try/catch isolation, logging, parameterized tests, stats, suite/module registration, and test-managed heap helpers.
- Important symbols/configuration: module params `enable`, `timeout`, `stats_enabled`; execution path `kunit_run_tests()` -> `kunit_run_one_test()` -> `kunit_run_case_catch_errors()`; memory helpers `kunit_kmalloc_array()`, `kunit_kfree()`, `kunit_kstrdup_const()`, teardown `kunit_cleanup()`.
- Dependencies/integration: ties together KUnit resources, string streams, try/catch, debugfs, device bus setup, static branches, module notifiers, and suite filtering/execution helpers.
- Risks/study notes: parameterized test TODOs are visible: some parameter cleanup paths are not wrapped in try/catch. `kunit_cleanup()` is LIFO by design and clears `current->kunit_test`; this ordering underpins resource, action, and device cleanup semantics everywhere else.

## `sources/bpf-next/lib/kunit/try-catch-impl.h`
- Purpose: tiny shared internal helper for initializing `struct kunit_try_catch`.
- Important symbols/configuration: inline `kunit_try_catch_init()` sets `test`, `try`, `catch`, and `timeout`.
- Dependencies/integration: included by both the implementation and its tests so setup logic stays consistent.
- Risks/study notes: no validation is done here; callers must provide a live `struct kunit_try_catch` and sensible timeout.

## `sources/bpf-next/lib/kunit/try-catch.c`
- Purpose: executes a potentially faulting/timing-out function in a helper kthread and invokes a catch handler on abnormal exit.
- Important symbols/configuration: `kunit_try_catch_throw()`, `kunit_generic_run_threadfn_adapter()`, `kunit_try_catch_run()`.
- Dependencies/integration: uses `kthread_create`, `wait_for_completion_timeout`, `kthread_stop`, `task_struct->vfork_done`, and KUnit logging.
- Risks/study notes: exit code mapping is subtle: thrown aborts use `-EFAULT`, initial thread state uses `-EINTR`, timeout becomes `-ETIMEDOUT`. A fresh kernel thread is created per run, so this is isolation-oriented rather than cheap.

## `sources/bpf-next/lib/kunit/user_alloc.c`
- Purpose: KUnit-managed userspace-style VM mapping helper for tests that need an attached `mm` and `vm_mmap()`.
- Important symbols/configuration: `kunit_attach_mm()`, `kunit_vm_mmap_init()`, `kunit_vm_mmap_free()`, `kunit_vm_mmap()`, resource structs `kunit_vm_mmap_resource` and `kunit_vm_mmap_params`.
- Dependencies/integration: relies on `mm_alloc`, `arch_pick_mmap_layout`, `kthread_use_mm`, `vm_mmap`, and KUnit resource management; imports namespace `EXPORTED_FOR_KUNIT_TESTING`.
- Risks/study notes: `kunit_vm_mmap_free()` intentionally does not call `vm_munmap()` because cleanup runs from the monitoring task after the test mm is gone. Error handling around `vm_mmap()` is suspicious in this snippet: it checks `if (!vres.addr)` instead of `IS_ERR_VALUE()`-style encoded errno handling.

## `sources/bpf-next/lib/linear_ranges.c`
- Purpose: helper library for translating between selector indices and values across one or more `struct linear_range` definitions.
- Important symbols/configuration: value-count helpers, `linear_range_get_value[_array]()`, selector search helpers `*_selector_low*`, `*_selector_high*`, and `linear_range_get_selector_within()`.
- Dependencies/integration: exports generic helpers for subsystems that model register fields or regulator-like stepped ranges.
- Risks/study notes: step-0 ranges are explicitly supported and get special-case selector behavior. Arithmetic is `unsigned int`-based, so very large ranges/steps can overflow without extra checks in this file.

## `sources/bpf-next/lib/list_debug.c`
- Purpose: slow-path validation and reporting helpers for doubly linked list operations under `LIST_HARDENED` / `DEBUG_LIST`.
- Important symbols/configuration: `__list_add_valid_or_report()` and `__list_del_entry_valid_or_report()`, both exported.
- Dependencies/integration: built on `CHECK_DATA_CORRUPTION`, `LIST_POISON*`, and standard `list_head` invariants.
- Risks/study notes: these are diagnostics, not recovery paths; failures signal likely memory corruption or misuse and are phrased for bug/exploit triage.

## `sources/bpf-next/lib/list_sort.c`
- Purpose: stable in-place mergesort for kernel `list_head` circular doubly linked lists.
- Important symbols/configuration: internal `merge()` and `merge_final()`, exported `list_sort()`, documented comparator contract and stability guarantees.
- Dependencies/integration: temporarily converts the circular doubly linked list into null-terminated singly linked runs, then restores `prev` links in the final merge.
- Risks/study notes: correctness depends on `cmp` obeying antisymmetry/transitivity. The implementation is performance-tuned and intentionally subtle; the long state-machine comment is the main study aid.

## `sources/bpf-next/lib/llist.c`
- Purpose: lockless singly linked list primitives for one-consumer/many-producer patterns.
- Important symbols/configuration: `llist_del_first()`, `llist_del_first_this()`, `llist_reverse_order()`.
- Dependencies/integration: uses acquire loads and `try_cmpxchg()` on `head->first`; intended to pair with the `llist_add*()` API defined elsewhere.
- Risks/study notes: `llist_del_first()` is explicitly single-consumer only. `llist_del_first_this()` is safe with multiple callers only when each targets a distinct node.

## `sources/bpf-next/lib/locking-selftest-hardirq.h`
- Purpose: macro shim selecting hardirq context helpers for the locking selftest generator.
- Important symbols/configuration: remaps `IRQ_ENABLE`, `IRQ_DISABLE`, `IRQ_ENTER`, `IRQ_EXIT` to hardirq variants.
- Dependencies/integration: included by `locking-selftest.c` via permutation-specific headers.
- Risks/study notes: no standalone logic; behavior comes entirely from macro composition order.

## `sources/bpf-next/lib/locking-selftest-mutex.h`
- Purpose: macro shim selecting mutex lock/unlock/init operations for generated selftests.
- Important symbols/configuration: `LOCK -> ML`, `UNLOCK -> MU`, `INIT -> MI`.
- Dependencies/integration: consumed by `locking-selftest.c` before `GENERATE_TESTCASE(...)` expansions.
- Risks/study notes: intentionally undefines unrelated read/write lock macros to prevent accidental reuse.

## `sources/bpf-next/lib/locking-selftest-rlock-hardirq.h`
- Purpose: composition header selecting rwlock read-lock operations plus hardirq context.
- Important symbols/configuration: includes `locking-selftest-rlock.h` then `locking-selftest-hardirq.h`.
- Dependencies/integration: used only by the macro-generated irq-context tests.
- Risks/study notes: ordering matters because later includes define the IRQ macros used by the generic event templates.

## `sources/bpf-next/lib/locking-selftest-rlock-softirq.h`
- Purpose: composition header selecting rwlock read-lock operations plus softirq context.
- Important symbols/configuration: includes `locking-selftest-rlock.h` and `locking-selftest-softirq.h`.
- Dependencies/integration: feeds non-RT softirq permutations in `locking-selftest.c`.
- Risks/study notes: standalone meaning is purely preprocessor-level.

## `sources/bpf-next/lib/locking-selftest-rlock.h`
- Purpose: macro shim for rwlock read-lock flavored test generation.
- Important symbols/configuration: `LOCK -> RL`, `UNLOCK -> RU`, `RLOCK -> RL`, `WLOCK -> WL`, `INIT -> RWI`.
- Dependencies/integration: lets one event template instantiate “same scenario, read-lock semantics”.
- Risks/study notes: this is why many selftests can compare write-lock and read-lock lockdep behavior with minimal duplicated code.

## `sources/bpf-next/lib/locking-selftest-rsem.h`
- Purpose: macro shim for rwsem read-lock flavored test generation.
- Important symbols/configuration: `LOCK -> RSL`, `UNLOCK -> RSU`, `RLOCK -> RSL`, `WLOCK -> WSL`, `INIT -> RWSI`.
- Dependencies/integration: used for rwsem-specific variants in the large selftest matrix.
- Risks/study notes: contrasts directly with `rlock.h`; the selftests exploit the fact that rwsems do not allow the same recursive read patterns as queued rwlocks here.

## `sources/bpf-next/lib/locking-selftest-rtmutex.h`
- Purpose: macro shim for RT-mutex variants of the generic locking selftests.
- Important symbols/configuration: `LOCK -> RTL`, `UNLOCK -> RTU`, `INIT -> RTI`.
- Dependencies/integration: only active when `CONFIG_RT_MUTEXES` paths in `locking-selftest.c` are built.
- Risks/study notes: read/write lock macros are intentionally undefined because RT mutexes are exclusive-only.

## `sources/bpf-next/lib/locking-selftest-softirq.h`
- Purpose: macro shim selecting softirq context helpers for the locking selftest generator.
- Important symbols/configuration: remaps `IRQ_DISABLE`, `IRQ_ENABLE`, `IRQ_ENTER`, `IRQ_EXIT` to softirq variants.
- Dependencies/integration: paired with spin/rwlock composition headers for non-RT irq-safety permutations.
- Risks/study notes: no runtime logic; all effects are via preprocessor substitution.

## `sources/bpf-next/lib/locking-selftest-spin-hardirq.h`
- Purpose: composition header selecting spinlock operations plus hardirq context.
- Important symbols/configuration: includes `locking-selftest-spin.h` and `locking-selftest-hardirq.h`.
- Dependencies/integration: drives hardirq-safe spinlock permutations in `locking-selftest.c`.
- Risks/study notes: simple composition only.

## `sources/bpf-next/lib/locking-selftest-spin-softirq.h`
- Purpose: composition header selecting spinlock operations plus softirq context.
- Important symbols/configuration: includes `locking-selftest-spin.h` and `locking-selftest-softirq.h`.
- Dependencies/integration: used for non-RT softirq spinlock permutations.
- Risks/study notes: simple composition only.

## `sources/bpf-next/lib/locking-selftest-spin.h`
- Purpose: macro shim for basic spinlock variants of the generic selftests.
- Important symbols/configuration: `LOCK -> L`, `UNLOCK -> U`, `INIT -> SI`.
- Dependencies/integration: expands common event templates into spinlock test functions.
- Risks/study notes: read/write lock macros are explicitly undefined to keep template usage honest.

## `sources/bpf-next/lib/locking-selftest-wlock-hardirq.h`
- Purpose: composition header selecting rwlock write-lock operations plus hardirq context.
- Important symbols/configuration: includes `locking-selftest-wlock.h` and `locking-selftest-hardirq.h`.
- Dependencies/integration: used for hardirq write-lock permutation generation.
- Risks/study notes: macro-only header.

## `sources/bpf-next/lib/locking-selftest-wlock-softirq.h`
- Purpose: composition header selecting rwlock write-lock operations plus softirq context.
- Important symbols/configuration: includes `locking-selftest-wlock.h` and `locking-selftest-softirq.h`.
- Dependencies/integration: used for non-RT softirq write-lock permutations.
- Risks/study notes: macro-only header.

## `sources/bpf-next/lib/locking-selftest-wlock.h`
- Purpose: macro shim for rwlock write-lock flavored tests.
- Important symbols/configuration: `LOCK -> WL`, `UNLOCK -> WU`, `RLOCK -> RL`, `WLOCK -> WL`, `INIT -> RWI`.
- Dependencies/integration: paired with shared event templates to compare write-lock behavior against read-lock behavior.
- Risks/study notes: important counterpart to `rlock.h`; many expected-failure differences in `locking-selftest.c` depend on which one was included.

## `sources/bpf-next/lib/locking-selftest-wsem.h`
- Purpose: macro shim for rwsem write-lock flavored tests.
- Important symbols/configuration: `LOCK -> WSL`, `UNLOCK -> WSU`, `RLOCK -> RSL`, `WLOCK -> WSL`, `INIT -> RWSI`.
- Dependencies/integration: drives rwsem test generation in the lockdep selftest matrix.
- Risks/study notes: macro-only, but central to the “same scenario across lock class” design.

## `sources/bpf-next/lib/locking-selftest.c`
- Purpose: exhaustive lockdep/locking API selftest harness covering deadlocks, recursion, irq-safety inversions, ww_mutex rules, fs reclaim nesting, wait contexts, local locks, and subclass-name behavior.
- Important symbols/configuration: large macro system (`GENERATE_TESTCASE`, permutation generators, `DO_TESTCASE_*` runners), state reset helpers (`init_shared_classes()`, `reset_locks()`), executor `dotest()`, and entrypoint `locking_selftest()`. Major config gates: `CONFIG_PREEMPT_RT`, `CONFIG_RT_MUTEXES`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_QUEUED_RWLOCKS`, `CONFIG_PROVE_RAW_LOCK_NESTING`.
- Dependencies/integration: directly exercises lockdep internals, raw/spin/rw/mutex/rwsem/rtmutex/local_lock APIs, ww_mutex, irq/softirq/RCU contexts, and printk-based reporting.
- Risks/study notes: this is intentionally invasive diagnostics code. It manipulates `debug_locks`, preempt counts, migration/RCU nesting, and shared static locks, so it is tightly coupled to kernel lockdep behavior and not reusable application logic.

## `sources/bpf-next/lib/lockref.c`
- Purpose: lock+refcount primitive with cmpxchg fast paths and spinlock fallback/ownership semantics.
- Important symbols/configuration: `CMPXCHG_LOOP`, `lockref_get()`, `lockref_get_not_zero()`, `lockref_put_return()`, `lockref_put_or_lock()`, `lockref_mark_dead()`, `lockref_get_not_dead()`, gated by `USE_CMPXCHG_LOCKREF`.
- Dependencies/integration: uses packed `lock_count` representation, `try_cmpxchg64_relaxed`, and `arch_spin_value_unlocked()` to avoid taking the embedded spinlock when possible.
- Risks/study notes: `lockref_put_or_lock()` returning `false` means the caller now owns `lockref->lock`; that retained-lock semantic is essential. `lockref_put_return()` has no slow-path decrement fallback here: failure or contention yields `-1`.

## `sources/bpf-next/lib/logic_iomem.c`
- Purpose: intercepts `ioremap`/`iounmap` and raw MMIO operations to route them through registered logical I/O memory regions.
- Important symbols/configuration: region registry `logic_iomem_add_region()`, encoded-area mapping via `IOREMAP_BIAS` / `AREA_SHIFT`, operation hooks `ioremap()`, `iounmap()`, `__raw_read*`, `__raw_write*`, `memset_io`, `memcpy_fromio`, `memcpy_toio`.
- Dependencies/integration: global `regions_list` and `mapped_areas[]`, `request_resource(&iomem_resource, ...)`, architecture fallback accessors when `CONFIG_INDIRECT_IOMEM_FALLBACK` is absent.
- Risks/study notes: `logic_iomem_add_region()` converts any `request_resource()` failure into `-ENOMEM`, losing the original errno. The whole scheme depends on synthetic tagged addresses matching `IOREMAP_BIAS`; invalid tagged addresses fall back to warning stubs or real arch ops.

## `sources/bpf-next/lib/logic_pio.c`
- Purpose: manages logical PIO ranges and translates between firmware-node-relative hardware addresses and the global logical PIO namespace.
- Important symbols/configuration: `logic_pio_register_range()`, `logic_pio_unregister_range()`, `find_io_range_by_fwnode()`, `logic_pio_to_hwaddr()`, `logic_pio_trans_hwaddr()`, `logic_pio_trans_cpuaddr()`, and generated `logic_in*/out*` families under `CONFIG_INDIRECT_PIO && PCI_IOBASE`.
- Dependencies/integration: uses RCU-protected global range list, firmware nodes, MMIO-vs-indirect range flags, and host-provided ops callbacks for indirect access.
- Risks/study notes: duplicate registration by `fwnode` returns `-EEXIST` and is documented as success-like. Registration can mutate the caller’s `new_range->size` down to `SZ_64K` for MMIO windows, so callers must treat the structure as in/out state.

## `sources/bpf-next/lib/lru_cache.c`
- Purpose: generic LRU cache / active-set tracker with explicit transaction semantics for changing which labeled elements are resident.
- Important symbols/configuration: `lc_create()`, `lc_destroy()`, `lc_reset()`, `lc_get()`, `lc_get_cumulative()`, `lc_try_get()`, `lc_put()`, `lc_del()`, `lc_committed()`, `lc_try_lock()`, internal flags `LC_LOCKED`, `LC_DIRTY`, `LC_STARVING`, `LC_PARANOIA`.
- Dependencies/integration: uses kmem caches, hlist hash buckets, separate `in_use` / `lru` / `free` / `to_be_changed` lists, and expects caller-side serialization beyond the internal paranoia checks.
- Risks/study notes: `lc_get()` may return an element whose current `lc_number` is different from the requested label because it has been reserved for a pending transaction; callers must inspect `lc_number`/`lc_new_number` and later call `lc_committed()`. The API is powerful but easy to misuse without understanding the dirty/starving transaction model.

## `sources/bpf-next/lib/lshrdi3.c`
- Purpose: libgcc-style helper implementing 64-bit logical right shift on platforms needing software support.
- Important symbols/configuration: exported `__lshrdi3()`, `DWunion`, `word_type`, 32-bit split logic using `high`/`low` halves.
- Dependencies/integration: wired into compiler runtime expectations via `linux/libgcc.h`.
- Risks/study notes: assumes 32-bit halfwords in the `DWunion` layout; this is low-level ABI glue rather than subsystem logic.

## `sources/bpf-next/lib/lwq.c`
- Purpose: lightweight single-linked queue with lockless enqueue and spinlock-protected dequeue/staging.
- Important symbols/configuration: `__lwq_dequeue()`, `lwq_dequeue_all()`, optional built-in test under `CONFIG_LWQ_TEST` with `lwq_exercise()` / `lwq_test()`.
- Dependencies/integration: combines `llist` for producer-side batching with `q->ready` staging, `spin_lock`, `wake_up_var()`, and kernel threads in the selftest.
- Risks/study notes: `__lwq_dequeue()` temporarily stores `q->ready = (void *)1` so the queue does not look transiently empty while reloading from `q->new`; correct behavior depends on `lwq_empty()` understanding that sentinel convention.

## `sources/bpf-next/lib/lz4/Makefile`
- Purpose: Kbuild fragment for the kernel’s LZ4 library objects.
- Important symbols/configuration: forces `ccflags-y += -O3`; conditionally builds `lz4_compress.o`, `lz4hc_compress.o`, and `lz4_decompress.o` from `CONFIG_LZ4_COMPRESS`, `CONFIG_LZ4HC_COMPRESS`, `CONFIG_LZ4_DECOMPRESS`.
- Dependencies/integration: pure build wiring; object presence is entirely config-driven.
- Risks/study notes: explicit `-O3` is notable because it overrides the more typical kernel optimization level for this directory, presumably for codec performance.
