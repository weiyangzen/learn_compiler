## `sources/bpf-next/lib/iomap.c`
- Purpose: generic `ioread*`/`iowrite*`, repeated port/MMIO transfers, and lightweight PIO cookie mapping for arches that do not override this logic.
- Important symbols/config: `PIO_OFFSET/PIO_MASK/PIO_RESERVED` encode PIO addresses into fake low-memory cookies; `IO_COND()` dispatches PIO vs MMIO; `CONFIG_64BIT`, `CONFIG_HAS_IOPORT_MAP`, and `CONFIG_PCI` gate 64-bit accessors, `ioport_map()`, and `pci_iounmap()`.
- Dependencies: low-level `inb/outb`, `readb/writeb`, `__raw_*`, endian helpers (`swab*`), KMSAN hooks (`__no_kmsan_checks`, `kmsan_check_memory`, `kmsan_unpoison_memory`), PCI/sysfs export machinery.
- Integration role: this is the default backend used by drivers and subsystems through exported symbols like `ioread8`, `iowrite32be`, `ioread32_rep`, `ioport_map`, etc.
- Risks: generic cookie scheme assumes MMIO mappings are not in low address space; repeated `__raw_*` helpers explicitly avoid byte-order conversion and barriers; invalid low cookies only warn via `bad_io_access()` and return all-ones fallback values.
- Study notes: 64-bit PIO helpers model device register ordering (`lo_hi` vs `hi_lo`); repeated-copy paths deliberately separate sanitization from transport semantics.

## `sources/bpf-next/lib/iomap_copy.c`
- Purpose: simple MMIO bulk copy helpers for 32-bit and 64-bit quantities without ordering or barrier guarantees.
- Important symbols/config: `__iowrite32_copy()`, `__ioread32_copy()`, `__iowrite64_copy()`; `#ifndef __iowrite32_copy` / `#ifndef __iowrite64_copy` allow arch overrides; `CONFIG_64BIT` selects `__raw_writeq()` vs falling back to doubled 32-bit writes.
- Dependencies: `linux/io.h` raw MMIO primitives, GPL-only symbol exports.
- Integration role: used by callers that want word-sized MMIO streaming rather than per-access wrappers.
- Risks: comments explicitly state access order is not guaranteed and no post-copy barrier is issued; callers must ensure alignment and device semantics.
- Study notes: this file is intentionally tiny and architecture-neutral, providing only fallback implementations.

## `sources/bpf-next/lib/iomem_copy.c`
- Purpose: generic fallbacks for `memset_io`, `memcpy_fromio`, and `memcpy_toio`.
- Important symbols/config: each helper is wrapped in `#ifndef` so arches can replace it; uses `IS_ALIGNED()`, `sizeof(long)`, and `CONFIG_64BIT` to optimize aligned bulk transfers.
- Dependencies: raw I/O accessors (`__raw_readb/l/q`, `__raw_writeb/l/q`), unaligned helpers (`get_unaligned`, `put_unaligned`), type/alignment headers.
- Integration role: common byte/word copy layer for drivers touching I/O memory windows.
- Risks: uses raw accessors, so no implicit barriers or endian conversion; correctness depends on callers using it only for memory-like I/O regions.
- Study notes: bulk phase is alignment-aware, then falls back to byte copies for leading/trailing fragments.

## `sources/bpf-next/lib/iommu-helper.c`
- Purpose: allocate a free contiguous area from an IOMMU bitmap while honoring alignment and boundary constraints.
- Important symbols/config: `iommu_area_alloc()` loops with `bitmap_find_next_zero_area()`, rejects spans crossing `boundary_size` via `iommu_is_span_boundary()`, and marks the result with `bitmap_set()`.
- Dependencies: bitmap helpers and `linux/iommu-helper.h` span/boundary logic.
- Integration role: shared helper for IOMMU drivers managing aperture allocation in page-like units.
- Risks: returns `-1` in an `unsigned long`; callers must treat that as failure explicitly. Boundary retry math depends on `shift` and `boundary_size` being coherent.
- Study notes: `size` is decremented before search so the last index is treated as unusable limit.

## `sources/bpf-next/lib/iov_iter.c`
- Purpose: core implementation of `struct iov_iter`: copying to/from diverse backing stores, advancing/reverting state, page extraction/pinning, and importing user iovecs.
- Important symbols/config: major exported APIs include `iov_iter_init`, `_copy_to_iter`, `_copy_from_iter`, `copy_page_*`, `iov_iter_advance/revert`, `iov_iter_*vec/*folio_queue/*xarray/*discard`, `iov_iter_get_pages*`, `iov_iter_extract_pages`, `iov_iter_extract_bvecs`, `import_iovec`, `import_ubuf`; `CONFIG_ARCH_HAS_COPY_MC` and `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE` add machine-check and cache-flush variants.
- Dependencies: heavy use of iterator-type predicates/macros from `linux/iov_iter.h`, usercopy/fault APIs, page/folio/xarray APIs, GUP/pin-user-pages, kmap local mapping, scatter-gather and block-layer types.
- Integration role: foundational plumbing for filesystems, networking, block, splice, DAX/pmem, and syscall import paths that operate on heterogeneous I/O buffers.
- Risks: many paths mutate iterator state on partial progress; callers must understand direction (`data_source`) semantics. Extraction APIs mix refs, pins, or neither depending on iterator type, so cleanup rules differ. Several helpers assume non-empty iterators and `BUG()` on impossible rewinds.
- Study notes: `iterate_and_advance()` is the central abstraction even though its definition is elsewhere; this file mainly supplies per-backend copy callbacks and iterator-type-specific state transitions.

## `sources/bpf-next/lib/irq_poll.c`
- Purpose: block-layer-style interrupt polling framework, conceptually similar to NAPI, driven from a softirq.
- Important symbols/config: `irq_poll_sched`, `irq_poll_complete`, `irq_poll_disable/enable/init`; per-CPU pending list `blk_cpu_iopoll`; global `irq_poll_budget`; `irq_poll_softirq()` enforces budget and a one-jiffy time window.
- Dependencies: softirq infrastructure, per-CPU lists, CPU hotplug (`cpuhp_setup_state_nocalls`), sleep/delay APIs.
- Integration role: lets drivers switch completion processing from hard IRQ context into softirq polling with budgeted fairness.
- Risks: driver `poll()` must obey ownership rules around `IRQ_POLL_F_SCHED`; disable path busy-waits with `msleep(1)` until scheduling clears; long-running pollers can rearm softirq repeatedly.
- Study notes: CPU-dead callback splices orphaned per-CPU poll lists onto the current CPU so work is not stranded.

## `sources/bpf-next/lib/irq_regs.c`
- Purpose: provide a default per-CPU storage location for saved IRQ register state.
- Important symbols/config: `DEFINE_PER_CPU(struct pt_regs *, __irq_regs)` behind `#ifndef ARCH_HAS_OWN_IRQ_REGS`; exported with `EXPORT_PER_CPU_SYMBOL`.
- Dependencies: percpu infrastructure and arch `irq_regs.h`.
- Integration role: fallback ABI point for code wanting access to current interrupt register frames on architectures that do not define their own storage.
- Risks: only exists when the architecture does not override it.
- Study notes: tiny file, but symbol visibility matters for arch-independent code.

## `sources/bpf-next/lib/is_single_threaded.c`
- Purpose: answer whether `current` is effectively the sole user of its `mm`.
- Important symbols/config: `current_is_single_threaded()` first checks `signal->live`, then fast-paths on `mm->mm_users == 1`, otherwise scans all processes/threads under RCU.
- Dependencies: scheduler task/signal/mm headers, `for_each_process`, `for_each_thread`, memory barriers.
- Integration role: shared helper for code that needs stronger-than-thread-group checks around `mm` exclusivity.
- Risks: intentionally broader than thread-group membership; it rejects shared-`mm` CLONE_VM users in other thread groups. The scan relies on subtle `smp_rmb()` handling for exiting `mm == NULL` threads.
- Study notes: kernel threads and the current task’s group leader are skipped during the global scan.

## `sources/bpf-next/lib/kasprintf.c`
- Purpose: allocate formatted strings in kernel memory, with an optimization for constant strings.
- Important symbols/config: `kvasprintf`, `kvasprintf_const`, `kasprintf`; `kvasprintf()` double-calls `vsnprintf()` and warns if sizes differ.
- Dependencies: slab allocators, string formatting, `kstrdup_const`/`kfree_const`.
- Integration role: standard convenience API used across the kernel for dynamic string assembly.
- Risks: double-formatting means formatters with inconsistent behavior would trigger `WARN`; `kvasprintf_const()` mutates `va_list` when handling `"%s"` specially, so callers must pass it in the normal one-shot style.
- Study notes: `kvasprintf_const()` can avoid allocation/copy when `fmt` or the sole `%s` argument is in rodata.

## `sources/bpf-next/lib/kfifo.c`
- Purpose: generic power-of-two ring buffer implementation with plain, record-based, usercopy, and DMA scatterlist helpers.
- Important symbols/config: allocation/init/free (`__kfifo_alloc_node`, `__kfifo_init`, `__kfifo_free`), push/pop/peek, `_r` record variants, usercopy helpers, DMA prepare/finish helpers; ring math uses `in/out` monotonic counters and `mask`.
- Dependencies: slab allocators, log2 helpers, usercopy, scatterlist, DMA mapping.
- Integration role: reusable FIFO primitive for drivers and subsystems needing lockless or externally synchronized circular buffers.
- Risks: correctness depends on power-of-two sizing and caller-side concurrency discipline; barriers are only `smp_wmb()`, not a full synchronization scheme. Record APIs store length headers inline and can truncate by `recsize` maximum.
- Study notes: element size (`esize`) is generalized, so byte counts are converted back and forth between element and storage units throughout.

## `sources/bpf-next/lib/klist.c`
- Purpose: reference-counted linked-list abstraction that supports safe iteration while nodes are inserted/removed concurrently.
- Important symbols/config: `klist_init`, add helpers, `klist_del`, `klist_remove`, iterator init/next/prev/exit; lowest bit of `n_klist` marks `KNODE_DEAD`.
- Dependencies: `kref`, `list_head`, spinlocks, scheduler sleep/wake primitives.
- Integration role: used where plain lists are unsafe because iterators must hold nodes alive through traversal and removal.
- Risks: deletion is two-phase: mark dead, then actual unlink on final ref release. `klist_remove()` blocks uninterruptibly until wakeup; misuse of `get/put` callbacks or embedded object lifetime can deadlock or leak.
- Study notes: iterator movement decrements the previous node’s ref while holding the list lock, then calls the external `put` callback after unlocking.

## `sources/bpf-next/lib/kobject.c`
- Purpose: core lifecycle, naming, sysfs registration, hierarchy, kset membership, and namespace support for `struct kobject`/`struct kset`.
- Important symbols/config: `kobject_init/add/del/get/put`, `kobject_set_name[_vargs]`, `kobject_rename`, `kobject_move`, `kobject_create_and_add`, `kset_register/unregister/create_and_add`, namespace registration helpers (`kobj_ns_type_register`, `kobj_ns_grab_current`, etc.); `CONFIG_DEBUG_KOBJECT_RELEASE` enables delayed cleanup.
- Dependencies: sysfs/kernfs, kref, slab/string helpers, random delay support, uevent layer, namespace ops.
- Integration role: central object model beneath sysfs-visible kernel subsystems and device hierarchy composition.
- Risks: callers must supply a valid `ktype` with a release method or risk leaks/use-after-free patterns. Sysfs state, uevent state, parent refs, and kset membership are tightly coupled; partially initialized objects still require `kobject_put()`.
- Study notes: names containing `/` are duplicated and rewritten to `!`; `create_dir()` both creates sysfs entries and turns on child namespace filtering when required.

## `sources/bpf-next/lib/kobject_uevent.c`
- Purpose: construct and deliver kobject uevents to userspace via netlink and optionally a usermode helper.
- Important symbols/config: `kobject_uevent_env`, `kobject_uevent`, `kobject_synth_uevent`, `add_uevent_var`; `CONFIG_NET` enables per-netns netlink sockets and broadcasting; `CONFIG_UEVENT_HELPER` adds helper path/sysctl execution.
- Dependencies: kobject/kset metadata, netlink/socket/skbuff layers, namespaces, UUID parsing, usermode helper infrastructure.
- Integration role: bridge from kernel object lifecycle events (`add/remove/change/move/...`) to userspace hotplug/device managers.
- Risks: environment buffer is bounded (`UEVENT_BUFFER_SIZE` via `struct kobj_uevent_env`), so large env payloads fail. Delivery semantics vary by namespace tagging and helper configuration. `KOBJ_UNBIND` strips `MODALIAS`.
- Study notes: synthetic uevents parse an action string plus UUID/`KEY=VALUE` args; broadcast path distinguishes untagged global delivery from tagged netns-local delivery.

## `sources/bpf-next/lib/kstrtox.c`
- Purpose: strict string-to-integer/boolean conversion APIs with overflow checking and `_from_user` wrappers.
- Important symbols/config: radix normalization via `_parse_integer_fixup_radix()`, bounded parser `_parse_integer_limit()`, typed frontends `kstrtoull`, `kstrtoll`, `kstrtouint`, `kstrtoint`, `kstrtou16/u8`, `kstrtobool`, and `*_from_user`.
- Dependencies: ctype helpers, math64 for overflow check division, usercopy.
- Integration role: canonical safe replacement for legacy `simple_strto*` parsing throughout the kernel.
- Risks: only bases up to 16 are supported; unsigned parsers reject `-`; `kstrtobool()` accepts only a narrow set of prefixes (`y/n`, `t/f`, `1/0`, `on/off`, etc.).
- Study notes: parser allows one trailing newline before NUL, matching sysfs/proc-style input.

## `sources/bpf-next/lib/kstrtox.h`
- Purpose: internal declarations for the shared integer parser used by `kstrtox.c`.
- Important symbols/config: `KSTRTOX_OVERFLOW` flag bit; declarations for radix fixup and parse helpers.
- Dependencies: consumed by `kstrtox.c`; not a general public API.
- Integration role: separates common parse internals from typed wrappers.
- Risks: helpers return encoded character-count/overflow information, so misuse outside the intended wrappers is easy.
- Study notes: header is intentionally minimal and private to `lib/`.

## `sources/bpf-next/lib/kunit/Kconfig`
- Purpose: configuration surface for KUnit core, debugfs integration, self-tests, example tests, autorun/default filters, and related options.
- Important symbols/config: `KUNIT` root tristate; optional `KUNIT_DEBUGFS`, `KUNIT_FAULT_TEST`, `KUNIT_TEST`, `KUNIT_EXAMPLE_TEST`, `KUNIT_ALL_TESTS`, `KUNIT_DEFAULT_ENABLED`, `KUNIT_AUTORUN_ENABLED`, default filter strings/timeouts, and `KUNIT_UML_PCI`.
- Dependencies: `select GLOB` for glob filtering; several defaults hinge on `KUNIT_ALL_TESTS`, `PANIC_ON_OOPS`, or `UML`.
- Integration role: controls which pieces of `lib/kunit/` build and how test execution defaults behave at boot.
- Risks: enabling “all tests” or fault tests can change boot behavior and emit deliberate BUG traces; default timeout is multiplied by speed class, so slow tests can become very long.
- Study notes: filter defaults are compile-time strings later exposed as module parameters in the executor.

## `sources/bpf-next/lib/kunit/Makefile`
- Purpose: defines how KUnit core, hooks, tests, and example suites are linked.
- Important symbols/config: `kunit-objs` aggregates framework pieces; `hooks.o` is built-in whenever `CONFIG_KUNIT` is set, even if KUnit itself is modular; debugfs and several tests are gated by config and sometimes `=y` only.
- Dependencies: driven directly by `CONFIG_KUNIT*` symbols from Kconfig.
- Integration role: encodes the split between framework runtime, always-built hooks, optional debugfs, and self/example tests.
- Risks: some tests only compile built-in (`string-stream-test.o`, `assert_test.o`), so module-vs-builtin behavior matters.
- Study notes: object composition shows the core framework is spread across multiple files but linked as one `kunit.o`.

## `sources/bpf-next/lib/kunit/assert.c`
- Purpose: formatting/serialization of KUnit assertion failures into `string_stream`s.
- Important symbols/config: `kunit_assert_prologue`, `kunit_assert_print_msg`, `kunit_*_assert_format` variants for unary, pointer, binary integer/pointer/string, memory, and `kunit_assert_hexdump`; `VISIBLE_IF_KUNIT` exposes helpers to tests.
- Dependencies: KUnit assertion structs, string-stream API, slab/string helpers.
- Integration role: converts structured assertion metadata into human-readable KTAP/log output.
- Risks: literal-detection helpers (`is_literal`, `is_str_literal`) affect whether value lines are suppressed, so formatting tests depend on these exact heuristics.
- Study notes: hexdump marks differing bytes as `<xx>` and is reused by memory assertion formatting.

## `sources/bpf-next/lib/kunit/assert_test.c`
- Purpose: KUnit self-tests for assertion-formatting helpers and literal-detection utilities.
- Important symbols/config: tests cover `is_literal`, `is_str_literal`, prologue/message formatting, all formatter variants, and hexdump behavior; `KUNIT_DEFINE_ACTION_WRAPPER(kfree_wrapper, ...)` cleans up string-stream output.
- Dependencies: KUnit test macros, internal `string-stream` API, exported helpers from `assert.c`.
- Integration role: regression coverage for textual failure output, not just logical pass/fail behavior.
- Risks: tests check substring presence rather than full exact strings in many cases, so they tolerate some formatting shifts but not semantic omissions.
- Study notes: helper `get_str_from_stream()` converts a fragmented stream into one allocated string and defers cleanup through KUnit actions.

## `sources/bpf-next/lib/kunit/attributes.c`
- Purpose: attribute metadata/filtering/printing support for KUnit suites and cases.
- Important symbols/config: internal `struct kunit_attr` table currently covers `speed`, `module`, and `is_init`; filtering parses operators from `op_list`; exported helpers include `kunit_print_attr`, `kunit_get_filter_count`, `kunit_next_attr_filter`, `kunit_filter_attr_tests`.
- Dependencies: KUnit suite/case structures and logging.
- Integration role: backs executor-side attribute filtering and optional attribute listing.
- Risks: values are passed as `void *`-encoded scalars, so type discipline is manual. Filter parsing mutates the input string in place and reports errors via both return value and `*err`.
- Study notes: unset test attributes fall back to suite attributes, then to per-attribute defaults during filtering.

## `sources/bpf-next/lib/kunit/debugfs.c`
- Purpose: expose per-suite KUnit results and rerun controls under debugfs.
- Important symbols/config: root dir `kunit`, per-suite files `results` and optionally `run`; `CONFIG_KUNIT_DEBUGFS` gates inclusion via header stubs.
- Dependencies: debugfs, seq_file, KUnit suite/test logging, string-stream fragments.
- Integration role: post-run inspection path and manual rerun mechanism for non-init suites.
- Risks: rerun path calls `__kunit_test_suites_init()` directly on write; logs are allocated once per suite and reused, so lifetime/order matters. If any test-case log allocation fails, all created logs are torn down.
- Study notes: `results` output is reconstructed as valid KTAP, including suite header lines not stored in the test logs themselves.

## `sources/bpf-next/lib/kunit/debugfs.h`
- Purpose: public/internal interface for KUnit debugfs helpers with no-op fallbacks when disabled.
- Important symbols/config: declarations or inline empty stubs for create/destroy/init/cleanup helpers under `CONFIG_KUNIT_DEBUGFS`.
- Dependencies: KUnit test types.
- Integration role: lets the rest of KUnit call debugfs hooks without `#ifdef` clutter.
- Risks: none beyond config-gated no-op behavior.
- Study notes: classic kernel header pattern for optional subsystem integration.

## `sources/bpf-next/lib/kunit/device-impl.h`
- Purpose: internal declarations for bringing up and tearing down the KUnit fake bus.
- Important symbols/config: `kunit_bus_init()` and `kunit_bus_shutdown()`.
- Dependencies: paired with `device.c`.
- Integration role: keeps the bus lifecycle private to KUnit internals while exposing it across implementation units.
- Risks: header comments explicitly mark it internal-only.
- Study notes: very small, but it defines the boundary between public device helpers and bus plumbing.

## `sources/bpf-next/lib/kunit/device.c`
- Purpose: KUnit-managed fake device and driver helpers built on a dedicated `kunit` bus.
- Important symbols/config: `kunit_bus_init/shutdown`, `kunit_driver_create`, `kunit_device_register_with_driver`, `kunit_device_register`, `kunit_device_unregister`; wrappers use KUnit actions for cleanup.
- Dependencies: driver core, DMA mask setup, KUnit resource/action allocators, internal bus declarations.
- Integration role: gives tests realistic `struct device`/`struct device_driver` instances without relying on external hardware or buses.
- Risks: `kunit_device_register_with_driver()` currently ignores the supplied `drv` beyond registration context and just returns a device on the bus; binding behavior must come from driver core matching elsewhere. Automatic cleanup assumes KUnit action tracking remains intact.
- Study notes: each fake device is parented under a root device named `"kunit"` and defaults to a 32-bit coherent DMA mask.

## `sources/bpf-next/lib/kunit/executor.c`
- Purpose: boot/module-parameter-driven KUnit suite selection, filtering, listing, execution, and optional shutdown.
- Important symbols/config: module params `action`, `autorun`, `filter_glob`, `filter`, `filter_action`; suite discovery via linker section symbols; helpers `kunit_filter_suites`, `kunit_exec_run_tests`, `kunit_exec_list_tests`, `kunit_merge_suite_sets`, `kunit_run_all_tests`.
- Dependencies: KUnit attributes/filtering, glob matching, module params, reboot/poweroff APIs.
- Integration role: orchestrator between statically registered suites and actual runtime behavior.
- Risks: filtering allocates copied suite/test-case arrays and sometimes mutates/owns those copies, so cleanup path is delicate. `action=list*` bypasses execution. Built-in init suites are merged and marked `is_init` dynamically.
- Study notes: filter-glob splits on the first `.` into suite-vs-test glob; attribute filtering is applied after glob filtering.

## `sources/bpf-next/lib/kunit/executor_test.c`
- Purpose: self-tests for executor filtering and parsing logic.
- Important symbols/config: validates glob parsing, suite/test filtering, empty-filter results, attribute parsing/filtering, and `skip` filter action behavior using fake suites.
- Dependencies: executor internals included directly into the builtin test path, KUnit attributes API.
- Integration role: regression coverage for suite-set copying and filter semantics.
- Risks: tests rely on synthetic suites allocated in test memory and copied again by filtering; helper cleanup via registered action is important to avoid leaks.
- Study notes: `alloc_fake_suite()` writes into the usually-const suite shape, reflecting that these are test-only fabricated objects.

## `sources/bpf-next/lib/kunit/hooks-impl.h`
- Purpose: internal declarations and installer for KUnit hook-function implementations exposed through `struct kunit_hooks_table`.
- Important symbols/config: declares `__kunit_fail_current_test_impl()` and `__kunit_get_static_stub_address_impl()`, and `kunit_install_hooks()` that assigns global hook pointers.
- Dependencies: `kunit/test-bug.h` hook table definitions.
- Integration role: indirection layer letting always-built hook storage point at framework-provided implementations when KUnit proper is present.
- Risks: until installed, hook pointers may be unset; callers must tolerate that contract from the wider framework.
- Study notes: header holds the installer inline rather than in a C file.

## `sources/bpf-next/lib/kunit/hooks.c`
- Purpose: always-built storage for KUnit static key state and hook table.
- Important symbols/config: `DEFINE_STATIC_KEY_FALSE(kunit_running)` and exported global `struct kunit_hooks_table kunit_hooks`.
- Dependencies: `kunit/test-bug.h`.
- Integration role: allows built-in code to check whether KUnit is active and use hook indirection even when the main framework is modular.
- Risks: storage-only file; real behavior depends on later initialization elsewhere.
- Study notes: Makefile comment explains why this object is built-in independently of the rest of KUnit.

## `sources/bpf-next/lib/kunit/kunit-example-test.c`
- Purpose: comprehensive example suite demonstrating most KUnit user-facing features: basic assertions, init/exit hooks, skipping, static stubs, params, resources, parameterized tests, shared context, and init-section suites.
- Important symbols/config: `KUNIT_CASE*` macros, `KUNIT_ARRAY_PARAM`, `kunit_activate_static_stub`, resource alloc/free/match helpers, `kunit_register_params_array`, and `kunit_test_init_section_suites`.
- Dependencies: KUnit core, static-stub support, resource API, module metadata.
- Integration role: documentation-as-code and smoke coverage for framework capabilities.
- Risks: some examples deliberately skip tests or use init-only functions/data, so consumers must distinguish demonstrative behavior from production test patterns.
- Study notes: the parameterized examples show both compile-time arrays and dynamically generated parameter arrays, plus parent-context resource sharing across parameter instances.
