## `sources/bpf-next/tools/sched_ext/scx_sdt.bpf.c`
- Purpose: sched_ext BPF scheduler that demonstrates arena-backed per-task storage plus a radix-tree-like allocator for task-local stats.
- Important symbols: `arena` map (`BPF_MAP_TYPE_ARENA`, arch-dependent `max_entries`/`map_extra`), `scx_alloc_*()` allocator path, `scx_task_map` task storage, `alloc_stats`, per-metric globals from `DEFINE_SDT_STAT`, `SCX_OPS_DEFINE(sdt_ops, ...)`.
- Dependencies: `scx/common.bpf.h`, `scx/bpf_arena_common.bpf.h`, local layout/types from `scx_sdt.h`, sched_ext helper APIs, UEI exit-reporting macros.
- Integration role: allocates `struct scx_stats` on `init_task`, updates stats in `select_cpu` / `enqueue` / `exit_task`, exposes counters through BSS for the userspace loader.
- Risks: verifier-sensitive loop patterns (`zero`, `can_loop`, `bpf_for`), hacky `scx_arena_subprog_init()` needed to make verifier associate arena pointers, global `alloc_lock` is a serialization hotspot, `arena_pages_used` exists in stats but is never updated in visible code.
- Study notes: the allocator is hierarchical bitmap allocation over `sdt_desc` + `sdt_chunk`; freeing bumps generation in `union sdt_id` and zeroes payload word-by-word to satisfy BPF constraints.

## `sources/bpf-next/tools/sched_ext/scx_sdt.c`
- Purpose: userspace loader/monitor for `sdt_ops`.
- Important symbols: `help_fmt`, `libbpf_print_fn`, restart loop via `UEI_ECODE_RESTART`, periodic reads from `skel->bss->stat_*` and `alloc_stats`.
- Dependencies: libbpf, `scx/common.h`, generated skeleton `scx_sdt.bpf.skel.h`, shared definitions from `scx_sdt.h`.
- Integration role: opens/loads/attaches the BPF struct_ops scheduler and prints scheduler/allocation counters once per second until signal or UEI exit.
- Risks: no explicit error-path handling around `SCX_OPS_OPEN/LOAD/ATTACH` in visible code; assumes BSS layout matches BPF globals exactly.
- Study notes: this is the consumer for the BPF-side BSS metrics; useful as the reference for which counters are intended to be externally observed.

## `sources/bpf-next/tools/sched_ext/scx_sdt.h`
- Purpose: shared ABI/layout header for the arena scheduler’s allocator and stats structures.
- Important symbols: `struct scx_alloc_stats`, `struct sdt_pool`, `union sdt_id`, `struct sdt_desc`, `struct sdt_chunk`, `struct scx_allocator`, `struct scx_stats`, constants in `enum sdt_consts`.
- Dependencies: BPF/non-BPF split via `__arena`; assumes kernel integer types/macros are already available from includers.
- Integration role: fixes memory layout shared between BPF program and userspace loader; `sdt_desc`/`sdt_chunk` define the allocator tree’s binary shape.
- Risks: allocator dimensions are compile-time fixed (`SDT_TASK_LEVELS=3`, `ENTS_PER_PAGE_SHIFT=9`); any mismatch with actual allocator logic would break index math.
- Study notes: `union sdt_id` is the key lifetime/reuse mechanism: `idx` is tree slot, `genn` increments on recycle for “unique-ish” IDs.

## `sources/bpf-next/tools/sched_ext/scx_show_state.py`
- Purpose: drgn script that introspects live kernel sched_ext state.
- Important symbols: `read_int`, `read_atomic`, `read_static_key`, `state_str`, direct reads from `prog[...]` names like `scx_root`, `scx_enable_state_var`, `__scx_enabled`.
- Dependencies: `drgn`, a live `prog` object from the drgn runtime, kernel symbol names exported in the target image.
- Integration role: read-only diagnostic tooling for the global sched_ext subsystem, not scheduler-specific.
- Risks: tightly coupled to symbol/field names; any kernel internal rename or layout change breaks the script.
- Study notes: useful for understanding which sched_ext state is globally observable without touching BPF programs.

## `sources/bpf-next/tools/sched_ext/scx_simple.bpf.c`
- Purpose: minimal example sched_ext BPF scheduler supporting global FIFO or weighted vtime scheduling.
- Important symbols: `fifo_sched` rodata knob, `vtime_now`, percpu `stats` map with `[local, global]`, callbacks `simple_select_cpu`, `simple_enqueue`, `simple_running`, `simple_stopping`, `simple_enable`, `simple_init`.
- Dependencies: `scx/common.bpf.h`, sched_ext DSQ helpers, UEI macros.
- Integration role: baseline/example scheduler; compared to `scx_sdt`, it uses map-based counters and simpler queueing semantics.
- Risks: `vtime_now` update is explicitly racy across CPUs; fairness behavior depends on shared DSQ and no explicit preemption logic.
- Study notes: shows two enqueue modes: direct local dispatch on idle target CPU, otherwise global DSQ insertion with optional vtime ordering.

## `sources/bpf-next/tools/sched_ext/scx_simple.c`
- Purpose: userspace loader and stat reader for `simple_ops`.
- Important symbols: `read_stats()` folds percpu array counters into totals; `-f` flips `skel->rodata->fifo_sched`.
- Dependencies: libbpf, `scx/common.h`, generated `scx_simple.bpf.skel.h`.
- Integration role: attaches the simple scheduler and prints local/global queue counts once per second.
- Risks: `read_stats()` assumes exactly two map entries and successful `libbpf_num_possible_cpus()`; minimal error reporting.
- Study notes: demonstrates the older pattern of userspace-side percpu map aggregation instead of BSS globals.

## `sources/bpf-next/tools/sched_ext/scx_userland.bpf.c`
- Purpose: sched_ext BPF half of a hybrid scheduler where some tasks stay kernel-scheduled and others are handed to a user-space scheduler.
- Important symbols: queue maps `enqueued` and `dispatched`, `task_ctx_stor`, counters `nr_failed_enqueues` / `nr_kernel_enqueues` / `nr_user_enqueues`, coordination flags `nr_queued`, `nr_scheduled`, `usersched_needed`, `usersched_pid`, `num_possible_cpus`.
- Dependencies: `scx/common.bpf.h`, shared task payload struct from `scx_userland.h`, sched_ext helpers for task lookup, DSQ insert, idle CPU selection, kicks.
- Integration role: kernel/userspace boundary. Tasks with restricted affinity are kept in kernel; unrestricted tasks are pushed to userspace via queue map and dispatched back through another queue.
- Risks: queue maps have fixed depth `4096`; overflow falls back to kernel dispatch. Correctness depends on single userspace scheduler process and coherent updates to `nr_queued` / `nr_scheduled`.
- Study notes: `update_idle()` is important; it wakes the userspace scheduler only when queued/scheduled work remains, preserving responsiveness.

## `sources/bpf-next/tools/sched_ext/scx_userland.c`
- Purpose: userspace scheduler implementing a simple vruntime-ordered run queue atop the BPF bridge.
- Important symbols: `struct enqueued_task`, `vruntime_head` list, `tasks` array sized by `/proc/sys/kernel/pid_max`, `batch_size`, `dispatch_batch()`, `drain_enqueued_map()`, `sched_main_loop()`.
- Dependencies: libbpf, pthreads, `sched_setscheduler(SCHED_EXT)`, `mlockall`, queue map FDs from `scx_userland.bpf.skel.h`, shared struct from `scx_userland.h`.
- Integration role: consumes enqueued-task records, maintains ordering in userspace, then feeds selected PIDs back to kernel through the `dispatched` queue.
- Risks: preallocates one `struct enqueued_task` per PID up to `pid_max`, so memory footprint scales with system configuration; linked-list ordering is O(n) per enqueue.
- Study notes: the process self-assigns `SCHED_EXT` so the BPF scheduler can explicitly run it when work is pending; `mlockall()` avoids allocator/locking hazards during scheduling.

## `sources/bpf-next/tools/sched_ext/scx_userland.h`
- Purpose: tiny shared UAPI-like header for kernel/userspace queue payloads.
- Important symbols: `struct scx_userland_enqueued_task { pid, sum_exec_runtime, weight; }`.
- Dependencies: expects integer typedefs like `__s32`, `u64` from includers.
- Integration role: exact memory layout for queue map entries exchanged between BPF and userspace.
- Risks: any field/order change is an ABI break between the BPF object and userspace binary.
- Study notes: only the minimum scheduling state is exported; userspace recomputes vruntime from deltas.

## `sources/bpf-next/tools/scripts/syscall.tbl`
- Purpose: canonical syscall number table for newer architectures.
- Important symbols/configuration: per-line schema is syscall number, ABI/tag, name, implementation symbol, optional compat symbol; includes arch-specific reserved ranges and newer syscall assignments through `rseq_slice_yield`.
- Dependencies: consumed by kernel tooling/code generation, not by C code directly in this prompt.
- Integration role: ABI source of truth for syscall numbering across arches and compat variants.
- Risks: editing is ABI-sensitive; reordering or renumbering breaks user/kernel contract. Duplicate-number lines are intentional across ABI classes and must be preserved carefully.
- Study notes: useful for tracing introduction points of newer syscalls (`bpf`, `io_uring_*`, `clone3`, `openat2`, `mseal`, etc.).

## `sources/bpf-next/tools/spi/Makefile`
- Purpose: out-of-tree-friendly build/install rules for SPI test utilities.
- Important symbols/configuration: `ALL_TARGETS := spidev_test spidev_fdx`, generated symlink staging under `$(OUTPUT)include/linux/spi`, inclusion of kernel toolchain make helpers.
- Dependencies: `../scripts/Makefile.include`, `tools/build/Makefile.include`, UAPI headers from `../../include/uapi/linux/spi`.
- Integration role: builds standalone userspace SPI utilities against exported kernel UAPI headers.
- Risks: relies on symlink creation into `$(OUTPUT)include`; unusual output dirs or missing permissions can break `prepare`.
- Study notes: the `$(build)=...` sub-make pattern is standard kernel-tools style for compiling per-target objects.

## `sources/bpf-next/tools/spi/spidev_fdx.c`
- Purpose: small SPI userspace diagnostic for full-duplex reads and two-transfer messages.
- Important symbols: `do_read()`, `do_msg()`, `dumpstat()`, CLI `-m`, `-r`, `-v`.
- Dependencies: spidev ioctl ABI from `<linux/spi/spidev.h>`, standard POSIX file/ioctl APIs.
- Integration role: example/test tool for direct `/dev/spidevB.D` interaction and configuration introspection.
- Risks: fixed 32-byte buffers cap transfer size; partial reads are treated as failure; minimal validation beyond bounds clamping.
- Study notes: `do_msg()` demonstrates `SPI_IOC_MESSAGE(2)` with a 1-byte TX followed by RX transfer, which is a useful spidev pattern example.

## `sources/bpf-next/tools/spi/spidev_test.c`
- Purpose: more complete SPI exerciser supporting mode flags, loopback checks, file/string payloads, throughput loops, and multi-bit bus modes.
- Important symbols: global CLI state (`mode`, `bits`, `speed`, `delay`, `word_delay`, `transfer_size`, `iterations`), `transfer()`, `parse_opts()`, `transfer_file()`, `transfer_buf()`.
- Dependencies: spidev ioctl ABI, standard libc/POSIX APIs, many SPI mode bits (`SPI_TX_QUAD`, `SPI_RX_OCTAL`, etc.).
- Integration role: primary generic SPI userspace validation tool in this subtree.
- Risks: many options are passed straight through with limited semantic validation; `random()` payload generation is not seeded here; loopback validation only occurs when `SPI_LOOP` is set.
- Study notes: good reference for how mode flags affect `spi_ioc_transfer.tx_nbits` / `rx_nbits` and when one direction buffer must be nulled.

## `sources/bpf-next/tools/testing/crypto/chacha20-s390/Makefile`
- Purpose: builds the `test_cipher` kernel module against the running kernel.
- Important symbols/configuration: `obj-m += test_cipher.o`, `test_cipher-y := test-cipher.o`, recursive module build via `/lib/modules/$(uname -r)/build`.
- Dependencies: current kernel build tree with module build support.
- Integration role: scaffolding for the s390 ChaCha20 self-test module.
- Risks: tied to the running kernel build headers/config; no cross-build handling in visible rules.
- Study notes: standard external module Makefile, intentionally minimal.

## `sources/bpf-next/tools/testing/crypto/chacha20-s390/run-tests.sh`
- Purpose: helper script to load required crypto modules, run test module repeatedly with multiple sizes, then dump recent `dmesg`.
- Important symbols/configuration: fixed size cases around block boundaries and very large buffers; comment notes `insmod` failure is expected.
- Dependencies: `lsmod`, `rmmod`, `modprobe`, `insmod`, `dmesg`, and the built `test_cipher.ko`.
- Integration role: manual test harness around the module’s init-time self-test behavior.
- Risks: unconditionally removes matching `chacha*` modules; assumes module names and local privileges; log tail length is fixed.
- Study notes: the “expected failure” comment matters: module init returns error by design, so load failure does not imply test failure.

## `sources/bpf-next/tools/testing/crypto/chacha20-s390/test-cipher.c`
- Purpose: kernel module that compares generic skcipher, s390-native skcipher, and `chacha_crypt_arch()` library behavior/performance.
- Important symbols: module params `size` and `debug`, `test_skcipher()`, `test_lib_chacha()`, `test_skcipher_encdec()`, `struct skcipher_def`.
- Dependencies: kernel crypto APIs, ChaCha library helpers, vmalloc/vzalloc, random input generation, kernel timing via `ktime_get_ns()`.
- Integration role: architecture-specific validation/benchmark shim for ChaCha20 on s390.
- Risks: module init always returns `-1`, so load reports failure even on success path; lots of includes are broader than used; timing and logs are informational, not rigorous benchmarking.
- Study notes: checks both decrypt correctness and ciphertext equality between implementations; library path uses fixed key/IV and 20 rounds.

## `sources/bpf-next/tools/testing/cxl/Kbuild`
- Purpose: top-level Kbuild for CXL test modules, including linker wrapping of core kernel symbols.
- Important symbols/configuration: many `ldflags-y += --wrap=...`, module aggregates `cxl_acpi`, `cxl_pmem`, `cxl_port`, `cxl_mem`, `cxl_core`, `dax_hmem`, `ccflags-y` includes plus `-D__mock=__weak` and `-DCXL_TEST_ENABLE=1`.
- Dependencies: production CXL and DAX source files under `drivers/`, config-conditional source lists, subordinate `test/` directory.
- Integration role: composes test modules by linking real driver objects with mock/test glue and symbol interposition.
- Risks: extremely sensitive to upstream symbol names and object composition; wrapper lists must match exported call sites exactly.
- Study notes: this is the key build-time mechanism enabling “real driver code under mocked dependencies” rather than standalone reimplementations.

## `sources/bpf-next/tools/testing/cxl/config_check.c`
- Purpose: compile-time guardrail ensuring required kernel config state for `cxl_test`.
- Important symbols: `check()` with `BUILD_BUG_ON()` assertions for 64-bit, CXL module configs, debugfs, memory hotplug, and test configs.
- Dependencies: kernel config macros from included headers/build environment.
- Integration role: forces bad test build environments to fail early at compile time.
- Risks: hard requirement on modules (`IS_MODULE`) rather than built-ins; any config model change requires updates here.
- Study notes: confirms this test suite assumes modular CXL components and specific extra test features enabled.

## `sources/bpf-next/tools/testing/cxl/cxl_acpi_test.c`
- Purpose: exports a watermark test symbol for the mocked `cxl_acpi` module.
- Important symbols: `cxl_test_watermark(cxl_acpi)`.
- Dependencies: `watermark.h` macro.
- Integration role: lets `cxl_test` verify it linked against the mocked/testing module variant.
- Risks: none beyond symbol naming consistency.
- Study notes: pattern repeats across several tiny `*_test.c` files.

## `sources/bpf-next/tools/testing/cxl/cxl_core_exports.c`
- Purpose: re-exports a CXL core symbol solely for use by tests.
- Important symbols: `EXPORT_SYMBOL_NS_GPL(cxl_num_decoders_committed, "CXL")`.
- Dependencies: `cxl.h` and the underlying symbol definition in linked core objects.
- Integration role: exposes otherwise unavailable helper needed by test-linked code such as decoder commit emulation.
- Risks: export surface changes can affect namespace hygiene and test linkage.
- Study notes: this file exists specifically to bridge production core internals into the test harness.

## `sources/bpf-next/tools/testing/cxl/cxl_core_test.c`
- Purpose: watermark symbol provider for the mocked `cxl_core` module.
- Important symbols: `cxl_test_watermark(cxl_core)`.
- Dependencies: `watermark.h`.
- Integration role: same watermark/linkage verification pattern.
- Risks: minimal.
- Study notes: purely build/link plumbing.

## `sources/bpf-next/tools/testing/cxl/cxl_mem_test.c`
- Purpose: watermark symbol provider for mocked `cxl_mem`.
- Important symbols: `cxl_test_watermark(cxl_mem)`.
- Dependencies: `watermark.h`.
- Integration role: linkage verification for the mem-side mocked module.
- Risks: minimal.
- Study notes: no runtime logic.

## `sources/bpf-next/tools/testing/cxl/cxl_pmem_test.c`
- Purpose: watermark symbol provider for mocked `cxl_pmem`.
- Important symbols: `cxl_test_watermark(cxl_pmem)`.
- Dependencies: `watermark.h`.
- Integration role: linkage verification.
- Risks: minimal.
- Study notes: identical pattern to sibling files.

## `sources/bpf-next/tools/testing/cxl/cxl_port_test.c`
- Purpose: watermark symbol provider for mocked `cxl_port`.
- Important symbols: `cxl_test_watermark(cxl_port)`.
- Dependencies: `watermark.h`.
- Integration role: linkage verification.
- Risks: minimal.
- Study notes: another macro-instantiated export.

## `sources/bpf-next/tools/testing/cxl/mock_acpi.c`
- Purpose: helper for finding a CXL host bridge ACPI device, with special handling for mocked bridges.
- Important symbols: `to_cxl_host_bridge()`, `get_cxl_mock_ops()`, `acpi_pci_find_root()`, `ACPI0016` HID check.
- Dependencies: ACPI core, `cxl_mock_ops` interface from `test/mock.h`, platform-device detection.
- Integration role: participates in steering ACPI/CXL discovery toward mock objects when test topology is active.
- Risks: relies on device-type assumptions (`dev_is_platform`, ACPI HID string, root finding); wrong classification could make tests bind to real infrastructure accidentally.
- Study notes: mock path is deliberately short-circuited before normal ACPI logic.

## `sources/bpf-next/tools/testing/cxl/test/Kbuild`
- Purpose: Kbuild for the subordinate CXL test modules.
- Important symbols/configuration: builds `cxl_test`, `cxl_mock`, `cxl_mock_mem`, `cxl_translate`; includes driver headers from CXL core.
- Dependencies: source files in this directory, kernel CXL headers, filtered `KBUILD_CFLAGS`.
- Integration role: assembles the test harness proper after top-level wrappers are in place.
- Risks: broad include access to driver-private headers means tight coupling to tree layout.
- Study notes: `cxl_mock_mem` and `cxl_translate` are separate modules, not just support objects inside `cxl_test`.

## `sources/bpf-next/tools/testing/cxl/test/cxl.c`
- Purpose: main CXL topology emulator and replay harness for CXL test scenarios.
- Important symbols: large fake topology arrays (`cxl_host_bridge`, `cxl_root_port`, `cxl_switch_*`, `cxl_mem`, `cxl_rcd`), packed `mock_cedt`, decoder registry (`DEFINE_XARRAY(decoder_registry)`), `cxl_mock_ops`, `cxl_test_init()/exit()`.
- Dependencies: platform devices, ACPI/CEDT types, CXL core APIs, genpool resource allocation, mock callback interface, watermark exports from linked test modules.
- Integration role: creates synthetic ACPI/CXL topology, intercepts discovery/decoder setup, persists decoder programming across re-enumeration, and exposes sysfs knobs like `decoder_reset_preserve_registry`.
- Risks: very high complexity and tight coupling to CXL core internals; registry keys encode `port->uport_dev` pointer plus decoder id, so replay assumptions are topology- and lifetime-sensitive; many paths rely on exact enumeration order.
- Study notes: the most important design is “use real CXL code with mocked enumeration/resources.” The decoder registry is central for region replay tests and differentiates enabled vs disabled decoder restoration.

## `sources/bpf-next/tools/testing/cxl/test/cxl_translate.c`
- Purpose: kernel module that validates CXL address translation helpers for HPA/DPA/position mapping, including XOR interleave math.
- Important symbols: module param array `table`, `to_hpa()`, `to_dpa()`, `to_pos()`, `parse_test_vector()`, `setup_xor_mapping()`, `test_random_params()`, `test_cxl_validate_translation_params()`.
- Dependencies: CXL core math helpers such as `cxl_calculate_hpa_offset()`, `cxl_calculate_dpa_offset()`, `cxl_do_xormap_calc()`, `eiw_to_ways()`.
- Integration role: focused validation module for address-translation logic independent of the large topology emulator.
- Risks: test-vector parsing uses decimal `sscanf` only; XOR mapping is hardcoded to one HBIG/xormap family; when test vectors are supplied, failures are logged but module init still runs through all vectors.
- Study notes: without parameters it runs internal property tests; with parameters it becomes a deterministic vector checker.

## `sources/bpf-next/tools/testing/cxl/test/hmem_test.c`
- Purpose: optional minimal `hmem_platform` device injector for dax_hmem-related test paths.
- Important symbols: module param `hmem_test`, static `hmem_test_device`, `hmem_test_init()/exit()`, custom release that zeroes the object.
- Dependencies: `drivers/dax/bus.h`, platform device registration.
- Integration role: enables mock hmem resource walking paths when the feature is requested.
- Risks: extremely small scaffold; no functional workqueue action, so it exists mainly as a device-presence trigger.
- Study notes: `mock.c` special-cases device name `hmem_platform.1`, so the fixed `.id = 1` here matters.

## `sources/bpf-next/tools/testing/cxl/test/mem.c`
- Purpose: mock CXL mem/rcd device driver implementing mailbox commands, event logs, security state, poison injection, firmware upload, and sysfs controls.
- Important symbols: `struct cxl_mockmem_data`, command-effect table `mock_cel`, mailbox dispatcher `cxl_mock_mbox_send()`, event log helpers, security command handlers, poison list handlers, firmware helpers, `cxl_mock_mem_probe()`.
- Dependencies: large swath of CXL mailbox/state APIs, crypto SHA256, delayed work, platform-driver framework, feature discovery helpers, poison/event/fw/security subsystems.
- Integration role: emulates device behavior beneath real CXL core code so userspace and kernel paths can exercise mailbox-driven functionality.
- Risks: global poison list is shared across devices and limited by fixed maxima; many command handlers encode spec interpretations in comments where spec behavior is ambiguous; async probe deliberately widens race windows.
- Study notes: this file is the behavioral heart of CXL mem emulation. The mailbox dispatcher shows exactly which opcodes are supported and how mock state backs each one.

## `sources/bpf-next/tools/testing/cxl/test/mock.c`
- Purpose: common wrapper/interposition layer routing selected ACPI/CXL calls to active mock ops.
- Important symbols: global SRCU-protected `mock` list, `register_cxl_mock_ops()`, `get_cxl_mock_ops()`, many `__wrap_*` functions matching `--wrap=` entries from Kbuild.
- Dependencies: `mock.h`, ACPI/CXL/NVDIMM APIs, linker wrapping configured in Kbuild.
- Integration role: runtime mux between real kernel behavior and test behavior based on whether the current object/device belongs to the mock topology.
- Risks: correctness depends on wrapper coverage and `is_mock_*` classification; missing `put_cxl_mock_ops()` or mis-scoped mock decisions would cause subtle cross-talk with real subsystems.
- Study notes: this is the indirection layer that makes the whole harness feasible without patching production driver sources directly.

## `sources/bpf-next/tools/testing/cxl/test/mock.h`
- Purpose: interface contract for CXL mock operations and related helpers.
- Important symbols: `struct cxl_mock_ops` callback table for ACPI parsing, decoder setup, CDAT parsing, DAX/hmem hooks, resource intersection hooks; registration helpers; `hmem_test_init/exit`.
- Dependencies: Linux list/ACPI/DAX/CXL types.
- Integration role: shared ABI between `cxl.c`, `mock.c`, and helpers like `mock_acpi.c`.
- Risks: callback table is large and semantically dense; adding/removing fields is a cross-file API change.
- Study notes: the callback set mirrors exactly the kernel touchpoints the harness needs to override.

## `sources/bpf-next/tools/testing/cxl/watermark.h`
- Purpose: declares watermark test symbols and provides the macro to export them.
- Important symbols: prototypes `cxl_*_test()`, macro `cxl_test_watermark(x)`.
- Dependencies: module/export and printk headers.
- Integration role: lightweight linkage check that mocked/test modules are the ones being resolved by `cxl_test`.
- Risks: naming mismatch breaks load-time or link-time validation.
- Study notes: the exported dummy functions are intentional “watermarks,” not functional tests.

## `sources/bpf-next/tools/testing/fault-injection/failcmd.sh`
- Purpose: run a command with kernel fault-injection knobs configured for slab or page-allocation failures.
- Important symbols/configuration: `FAILCMD_TYPE` env selects `failslab` vs `fail_page_alloc`; option forwarding into debugfs fault attributes; `restore_values()` trap; `exit_if_not_hex()` for address-range knobs.
- Dependencies: root, mounted debugfs, corresponding fault-injection debugfs directory, `/proc/sys/vm/oom_kill_allocating_task`.
- Integration role: operational test utility for reproducible allocation-failure scenarios around arbitrary commands.
- Risks: writes global kernel fault-injection state, so misuse affects the whole system; only some parameters are validated; command is executed via `bash -c`.
- Study notes: `echo 1 > /proc/self/make-it-fail` scopes injection to the target task when task filtering is enabled.

## `sources/bpf-next/tools/testing/ktest/compare-ktest-sample.pl`
- Purpose: compare options referenced by `ktest.pl` against keys present in `sample.conf`.
- Important symbols: regex extraction into `%opt` and `%samp`, output prefixes `opt =` and `samp =`.
- Dependencies: files `ktest.pl` and `sample.conf` in the working directory.
- Integration role: maintenance script for keeping sample configuration coverage aligned with implementation.
- Risks: regex-based extraction is heuristic and may miss dynamically constructed option names or produce false positives.
- Study notes: simple one-off consistency checker, not a parser for full config semantics.

## `sources/bpf-next/tools/testing/ktest/config-bisect.pl`
- Purpose: bisect Kconfig differences between known-good and known-bad configs by iteratively generating intermediate `.config` states.
- Important symbols: config parsing/comparison helpers, `make_oldconfig()`, `process_new_config()`, `run_config_bisect()`, `.tmp` checkpoint files, support for `-l`, `-b`, `-r`.
- Dependencies: Perl, writable kernel tree/build dir, working `make olddefconfig`/fallbacks, interactive stdin for overwrite prompts unless reset flag is used.
- Integration role: automation around config-space bisection for build/boot/test regressions.
- Risks: destructive to target `.config` in the build dir; dependency handling is heuristic because Kconfig may rewrite requested changes; script is large and imperative with many global hashes.
- Study notes: the core technique is “start from one config and replace about half the differing symbols with values from the other, then re-normalize with oldconfig.”

## `sources/bpf-next/tools/testing/ktest/examples/bootconfigs/verify-boottrace.sh`
- Purpose: verify expected tracing/bootconfig state under `/sys/kernel/tracing`.
- Important symbols: helper functions `compare_file`, `compare_file_partial`, `file_contains`, `compare_mask`; hardcoded expectations for triggers, filters, instances, clocks, masks, and snapshot state.
- Dependencies: tracing filesystem mounted at `/sys/kernel/tracing`, shell utilities `cat`, `sed`, `grep`.
- Integration role: post-boot assertion script for a specific bootconfig/tracing setup example.
- Risks: brittle to formatting differences in tracing files and exact instance names; exits on first mismatch.
- Study notes: good catalog of what a nontrivial boot-time tracing configuration should materialize into at runtime.

## `sources/bpf-next/tools/testing/ktest/examples/bootconfigs/verify-functiongraph.sh`
- Purpose: verify a smaller function-graph tracing bootconfig scenario.
- Important symbols: same helper pattern as sibling script; checks `tracing_on`, `current_tracer`, start/end kprobe events and triggers.
- Dependencies: tracing fs and standard shell tools.
- Integration role: example-specific validator for function_graph boot tracing setup.
- Risks: assumes kprobe event text formatting and event naming remain stable.
- Study notes: this script focuses on “trace on at start event, trace off at end event” behavior.

## `sources/bpf-next/tools/testing/ktest/examples/bootconfigs/verify-tracing.sh`
- Purpose: verify a broader tracing bootconfig example with global and per-instance settings.
- Important symbols: helper functions, checks for tracer/options/buffer size/snapshot/global clock, multiple event enables, per-instance enablement, and proc sysctls.
- Dependencies: tracing fs plus `/proc/sys/kernel/*` knobs.
- Integration role: regression script for validating bootconfig-driven tracing state.
- Risks: mixes tracing fs and procfs checks; exact strings like selected trace clock are environment-sensitive.
- Study notes: covers both global tracing configuration and named instance configuration, which is useful for bootconfig feature coverage.

## `sources/bpf-next/tools/testing/ktest/examples/crosstests.conf`
- Purpose: example `ktest.pl` configuration for cross-compile-only test matrices across many architectures.
- Important symbols/configuration: variable conventions (`:=` vs `=`), `BUILD_DIR`, `OUTPUT_DIR`, `MAKE_CMD`, many `TEST_START IF ...` blocks per arch, optional `RUN`, optional bisect test stanza, inert defaults at end to satisfy ktest.
- Dependencies: `ktest.pl` semantics, installed cross-toolchains under `/usr/local/gcc-...`, a kernel git tree at `BUILD_DIR`.
- Integration role: sample config demonstrating how ktest orchestrates many build-only cross-arch jobs and optional config bisecting.
- Risks: heavily environment-specific; comments warn some targets are known failing and gated by `DO_FAILED`; persistence semantics of variables/options are subtle.
- Study notes: the file doubles as living documentation of ktest config language, especially conditional `TEST_START` blocks and the difference between variables and options.
