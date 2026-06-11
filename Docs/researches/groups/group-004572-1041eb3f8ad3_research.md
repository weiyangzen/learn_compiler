## `sources/bpf-next/tools/testing/memblock/tests/basic_api.c`
- Purpose: exhaustive selftest coverage for core `memblock` APIs: add/reserve/remove/free, bottom-up mode, trim, overlap queries, and NUMA node tagging.
- Important symbols: `memblock_basic_checks()` is the suite entrypoint; per-API aggregators like `memblock_add_checks()` and many focused `*_check()` cases encode expected merge/split/truncation behavior. `FUNC_ADD` / `FUNC_RESERVE` / `FUNC_REMOVE` / `FUNC_FREE` / `FUNC_TRIM` drive verbose prefixes.
- Dependencies: `basic_api.h`, `common.h` helpers/macros, `linux/memblock.h`, `CONFIG_NUMA`, and dummy-memory helpers such as `dummy_physical_memory_init()` for resize / double-array cases.
- Integration role: validates semantic contracts of the in-kernel memblock implementation from userspace-style test code, especially region coalescing, boundary handling near `PHYS_ADDR_MAX`, and array growth via `memblock_allow_resize()`.
- Risks: heavy reliance on global `memblock` state; resize tests temporarily replace `memblock.{memory,reserved}.regions` and must restore pointers/counters correctly to avoid cross-test corruption; NUMA-specific coverage disappears when `CONFIG_NUMA` is off.
- Study notes: the most valuable cases are the “many” / “all_locations” / “may_conflict” reserve tests, which are regression-style checks for `memblock_double_array()` allocation correctness under pressure.

## `sources/bpf-next/tools/testing/memblock/tests/basic_api.h`
- Purpose: tiny public header for the basic memblock test suite.
- Important symbols: declares `int memblock_basic_checks(void);`.
- Dependencies: includes `common.h`, so consumers inherit the shared test harness and assertions.
- Integration role: lets a higher-level test runner call the full basic API suite without exposing internal helpers.
- Risks: none beyond tight coupling to `common.h` include layout.
- Study notes: this file is intentionally minimal; most behavior lives in `basic_api.c`.

## `sources/bpf-next/tools/testing/memblock/tests/common.c`
- Purpose: shared harness/state for memblock selftests: environment reset, dummy physical memory management, argument parsing, and verbose prefix/test reporting.
- Important symbols: `reset_memblock_regions()`, `reset_memblock_attributes()`, `setup_memblock()`, `setup_numa_memblock()`, `dummy_physical_memory_*()`, `parse_args()`, prefix stack helpers, and `movable_node_enabled` stub state.
- Dependencies: `tests/common.h`, libc (`string.h`, `getopt.h`), memblock globals from kernel headers, and `kselftest` result printers.
- Integration role: centralizes reusable setup/teardown so individual tests can focus on memblock semantics instead of allocation and logging boilerplate.
- Risks: `reset_memblock_regions()` zeroes only currently counted entries, so stale data outside `cnt` is tolerated by convention; `memory_block.base` ownership changes between `setup_memblock()` and dummy-memory flows; `verbose` gates nearly all output, so silent assertion aborts are expected in non-verbose runs.
- Study notes: `setup_numa_memblock()` deliberately toggles region flags based on `movable_node_is_enabled()`, which matters for hotplug/movable-node behavior in NUMA-sensitive tests.

## `sources/bpf-next/tools/testing/memblock/tests/common.h`
- Purpose: shared declarations, test constants, assertion macros, and small inline helpers for the memblock test suite.
- Important symbols: `MEM_SIZE`, `PHYS_MEM_SIZE`, `INIT_MEMBLOCK_REGIONS`, `ASSERT_*` macros, `PREFIX_PUSH()`, `struct test_memory`, `struct region`, `run_top_down()`, `run_bottom_up()`, `assert_mem_content()`.
- Dependencies: libc headers plus kernel headers (`linux/memblock.h`, `linux/sizes.h`, `kselftest.h`).
- Integration role: standardizes memblock test idioms and wraps assertion/reporting so failures surface consistently.
- Risks: assertion macros abort immediately through `assert()`, so cleanup after a failed check is skipped; `ASSERT_MEM_NE()` enforces every byte differs from the expected value, which is stricter than “buffer not all zero”.
- Study notes: `run_top_down()` / `run_bottom_up()` show how alloc-oriented tests can be parameterized over allocation direction even though this particular work item mostly covers API semantics.

## `sources/bpf-next/tools/testing/nvdimm/Kbuild`
- Purpose: kernel build recipe for NVDIMM test modules and wrapped symbol interposition.
- Important symbols/configuration: many `ldflags-y += --wrap=...` directives redirect MMIO/resource/ACPI helpers to test wrappers; object selection is gated by `CONFIG_LIBNVDIMM`, `CONFIG_ACPI_NFIT`, `CONFIG_DAX`, `CONFIG_DEV_DAX`, etc.
- Dependencies: pulls production objects from `drivers/nvdimm`, `drivers/acpi/nfit`, and `drivers/dax` while layering test objects like `pmem_test.o`, `device_dax_test.o`, `config_check.o`.
- Integration role: builds hybrid modules that link real subsystem code against test shims from this directory, enabling controlled unit/integration testing in-module.
- Risks: correctness depends on linker `--wrap` coverage matching all external side effects; config skew can silently drop modules or change test surface.
- Study notes: this is the ABI/tooling pivot of the NVDIMM subset; the wrapper list tells you exactly which kernel interfaces are being virtualized.

## `sources/bpf-next/tools/testing/nvdimm/Makefile`
- Purpose: thin out-of-tree module build/install wrapper.
- Important symbols/configuration: `KDIR ?= ../../../`; `default` invokes `$(MAKE) -C $(KDIR) M=$$PWD`; `install` delegates to `modules_install`.
- Dependencies: kernel top-level build system.
- Integration role: convenience entrypoint for developers to build the test modules from this subdirectory.
- Risks: assumes relative source layout and a compatible kernel build tree.
- Study notes: no custom flags here; substantive build logic is in `Kbuild`.

## `sources/bpf-next/tools/testing/nvdimm/acpi_nfit_test.c`
- Purpose: watermark/mock companion for ACPI NFIT testing plus an override for dirty-shutdown status.
- Important symbols: `nfit_test_watermark(acpi_nfit)` emits `acpi_nfit_test()`, and strong definition `nfit_intel_shutdown_status()` sets `NFIT_MEM_DIRTY_COUNT` and `dirty_shutdown = 42`.
- Dependencies: `watermark.h`, `<nfit.h>`, kernel module infrastructure.
- Integration role: ensures test modules bind against mocked test implementations rather than stock base-tree behavior, and injects deterministic shutdown metadata.
- Risks: strong override behavior is link-order sensitive by design.
- Study notes: the `42` value is echoed elsewhere in tests/sysfs expectations, so it is part of the visible contract.

## `sources/bpf-next/tools/testing/nvdimm/config_check.c`
- Purpose: compile-time sanity check that required NVDIMM-related configs are built as modules.
- Important symbols: single `check()` function with `BUILD_BUG_ON(!IS_MODULE(...))` assertions; ACPI NFIT check is conditional on `IS_ENABLED(CONFIG_ACPI_NFIT)`.
- Dependencies: `linux/bug.h` and Kconfig symbols.
- Integration role: prevents loading/running tests in incompatible configurations where wrapped modular linkage would not work.
- Risks: fails at build time rather than runtime; deliberately strict about module-vs-built-in form.
- Study notes: this file is included into multiple module objects, so the same config contract is enforced across test targets.

## `sources/bpf-next/tools/testing/nvdimm/dax-dev.c`
- Purpose: test-specific `dax_pgoff_to_phys()` implementation for device-dax when backing memory may be vmalloc-based test memory.
- Important symbols: `dax_pgoff_to_phys(struct dev_dax *, pgoff_t, unsigned long)`.
- Dependencies: `test/nfit_test.h`, `drivers/dax/dax-private.h`, `get_nfit_res()`, `vmalloc_to_page()`, `page_to_pfn()`.
- Integration role: translates DAX offsets to physical addresses while falling back to page-backed translation for nfit test resources that are not truly linear physical memory.
- Risks: returns `-1` cast as `phys_addr_t` for failure; only supports vmalloc-backed resources when `region->align <= PAGE_SIZE`.
- Study notes: this is one of the key ABI-bridging shims that lets real DAX code operate on synthetic memory.

## `sources/bpf-next/tools/testing/nvdimm/dax_pmem_test.c`
- Purpose: watermark stub for DAX PMEM tests.
- Important symbols: `nfit_test_watermark(dax_pmem)`.
- Dependencies: `watermark.h`, module infrastructure.
- Integration role: proves the linked module is using the test-local mock symbol, not the production tree symbol.
- Risks: minimal; purely a link/trace sentinel.
- Study notes: same pattern repeats across several `*_test.c` watermark files.

## `sources/bpf-next/tools/testing/nvdimm/device_dax_test.c`
- Purpose: watermark stub for device-dax tests.
- Important symbols: `nfit_test_watermark(device_dax)`.
- Dependencies: `watermark.h`.
- Integration role: same sentinel role as other watermark files.
- Risks: minimal.
- Study notes: useful only as a link-validation hook.

## `sources/bpf-next/tools/testing/nvdimm/libnvdimm_test.c`
- Purpose: watermark stub for libnvdimm tests.
- Important symbols: `nfit_test_watermark(libnvdimm)`.
- Dependencies: `watermark.h`.
- Integration role: confirms mocked linkage.
- Risks: minimal.
- Study notes: no runtime behavior beyond debug print and exported symbol.

## `sources/bpf-next/tools/testing/nvdimm/pmem-dax.c`
- Purpose: test-specific `__pmem_direct_access()` implementation that adapts PMEM DAX access to vmalloc-backed test resources and badblock injection.
- Important symbols: `__pmem_direct_access(struct pmem_device *, pgoff_t, long, enum dax_access_mode, void **, unsigned long *)`.
- Dependencies: `test/nfit_test.h`, `<pmem.h>`, `<nd.h>`, `is_bad_pmem()`, `get_nfit_res()`, `vmalloc_to_page()`.
- Integration role: substitutes for normal PMEM direct-access logic in the test-linked module so filesystem/DAX paths can still obtain PFNs and virtual addresses.
- Risks: intentionally limits test DAX to one page at a time for vmalloc-backed resources; mixes physical and vmalloc-derived PFNs depending on backing type.
- Study notes: compare with `dax-dev.c`; both solve the same “synthetic memory is not real physical memory” problem at different layers.

## `sources/bpf-next/tools/testing/nvdimm/pmem_test.c`
- Purpose: watermark stub for PMEM tests.
- Important symbols: `nfit_test_watermark(pmem)`.
- Dependencies: `watermark.h`.
- Integration role: link-validation helper.
- Risks: minimal.
- Study notes: no independent logic.

## `sources/bpf-next/tools/testing/nvdimm/test/Kbuild`
- Purpose: build recipe for the lower-level NFIT/ND test modules.
- Important symbols/configuration: `obj-m += nfit_test.o`, `obj-m += nfit_test_iomap.o`; if `CONFIG_ACPI_NFIT=m`, `nfit_test-y := nfit.o` and separate `ndtest.o`, otherwise `nfit_test-y := ndtest.o`.
- Dependencies: includes driver headers via `ccflags-y`.
- Integration role: selects whether the primary test module exercises ACPI-NFIT (`nfit.c`) or non-NFIT (`ndtest.c`) paths, and always builds the I/O/resource wrapper module (`iomap.c`).
- Risks: behavior changes materially with `CONFIG_ACPI_NFIT`; same module name can be backed by different source objects.
- Study notes: this conditional is central to understanding why both `nfit.c` and `ndtest.c` exist.

## `sources/bpf-next/tools/testing/nvdimm/test/iomap.c`
- Purpose: wrapper/interposition layer for mapping, unmapping, resource reservation, and ACPI evaluation against synthetic NVDIMM test resources.
- Important symbols: `nfit_test_setup()/teardown()`, `get_nfit_res()`, `__wrap_*` functions for `ioremap`, `memremap`, `devm_memremap_pages`, region request/release, `acpi_evaluate_object`, and `acpi_evaluate_dsm`.
- Dependencies: `nfit_test.h`, RCU lists, devres, resource management, ACPI, memory-mapping APIs.
- Integration role: this is the runtime counterpart to Kbuild `--wrap=` flags; it routes accesses hitting test-owned resource ranges into in-memory buffers instead of real platform resources.
- Risks: resource bookkeeping is manual and stateful; wrapper correctness depends on `get_nfit_res()` range matching; some wrappers treat addresses as either resource starts or buffer pointers, so aliasing mistakes would be subtle.
- Study notes: `devm_memremap_pages()` handling is more involved because it must emulate `dev_pagemap` lifetime and refcount teardown, not just raw pointer substitution.

## `sources/bpf-next/tools/testing/nvdimm/test/ndtest.c`
- Purpose: synthetic non-ACPI NVDIMM bus/platform test driver that instantiates DIMMs, regions, labels, resources, and sysfs knobs for libnvdimm testing.
- Important symbols: static topology data (`dimm_group1`, `dimm_group2`, `bus0_regions`, `bus1_regions`, `bus_configs`), command handler `ndtest_ctl()`, resource allocator `ndtest_alloc_resource()`, region creation `ndtest_create_region()`, bus/device init/teardown in `ndtest_init()` / `ndtest_probe()`.
- Dependencies: `watermark.h`, `nfit_test.h`, `ndtest.h`, libnvdimm APIs, `gen_pool`, `vmalloc`, platform driver model, `nfit_test_setup()` for I/O wrapper registration.
- Integration role: provides a fake NVDIMM environment without NFIT tables, exercising bus registration, DIMM attributes, label/config commands, and PMEM / IO namespace region construction.
- Risks: hardcoded topology sizes (`NUM_DCR = 4`, `NDTEST_MAX_MAPPING = 6`) and DMA/resource pool assumptions must match the synthetic config; resource lifetime is devm-driven but also tracked globally in `instances[]`.
- Study notes: the `fail_cmd` / `fail_cmd_code` sysfs knobs are deliberate failure-injection points for command-path tests.

## `sources/bpf-next/tools/testing/nvdimm/test/ndtest.h`
- Purpose: shared type definitions for the `ndtest` synthetic NVDIMM driver.
- Important symbols: `struct ndtest_priv`, `struct ndtest_dimm`, `struct ndtest_mapping`, `struct ndtest_region`, `struct ndtest_config`, `struct ndtest_blk_mmio`.
- Dependencies: platform device and libnvdimm headers.
- Integration role: describes the in-memory topology/configuration model consumed by `ndtest.c`.
- Risks: fields like `u8 num_regions` / `u8 num_mappings` assume small topologies; ownership/lifetime rules are implicit rather than encoded.
- Study notes: `ndtest_region.range_index` surfaces into sysfs via the `papr/range_index` attribute.

## `sources/bpf-next/tools/testing/nvdimm/test/nfit.c`
- Purpose: large ACPI NFIT test harness that synthesizes NFIT tables, DIMM/SPA/DCR resources, command handling, firmware/security/SMART/ARS behavior, hotplug notifications, and bus-level DSM responses.
- Important symbols: `struct nfit_test`, `nfit_test_ctl()` command multiplexer, per-command handlers for label access, ARS, SMART, Intel firmware update, security state, SPA translation, error injection, and activation; topology builders `nfit_test0_alloc/setup()` and `nfit_test1_alloc/setup()`; `nfit_ctl_test()` regression probe for `acpi_nfit_ctl()`.
- Dependencies: heavy use of ACPI NFIT/libnvdimm internals (`acpi_nfit_desc`, `nfit_mem`, `acpi_nfit_init`, `__acpi_nfit_notify`), `nfit_test.h`, `watermark.h`, `gen_pool`, workqueues, badrange tracking, and wrapped I/O infrastructure from `iomap.c`.
- Integration role: this is the core integration-test environment for ACPI-driven NVDIMM behavior, linking real subsystem code against synthetic tables, resources, and DSM results.
- Risks: very stateful and broad in scope; multiple global/static control planes (`instances[]`, `result`, `last_activate`, security arrays, fail-code arrays) can make ordering assumptions fragile; table construction is hand-packed and offset-based, so structure-size changes are dangerous.
- Study notes: `nfit_test0_setup()` is the most important study target because it manually encodes the NFIT topology and enabled command masks; `nfit_ctl_test()` is a focused ABI-compat regression test for `acpi_nfit_ctl()` buffer semantics.

## `sources/bpf-next/tools/testing/nvdimm/test/nfit_test.h`
- Purpose: shared ABI/header for NVDIMM test wrappers, synthetic command payloads, and resource descriptors.
- Important symbols: `struct nfit_test_resource`, `struct nfit_test_request`, custom command structs like `nd_cmd_translate_spa`, ARS injection structs, Intel SMART / firmware structs, wrapper function prototypes, `nfit_test_setup()/teardown()`, `get_nfit_res()`.
- Dependencies: ACPI, list, UUID, IO/resource, spinlock headers.
- Integration role: formalizes the contract between wrapper code (`iomap.c`) and synthetic bus implementations (`nfit.c`, `ndtest.c`), and exposes test-only DSM/ARS command numbers.
- Risks: packed structs define binary interfaces used in command buffers; any layout drift would break command emulation.
- Study notes: the custom command-number defines and packed payload structs are the clearest map of the emulated bus-DSM API surface.

## `sources/bpf-next/tools/testing/nvdimm/watermark.h`
- Purpose: declares watermark test entrypoints and defines a macro to emit exported mock functions.
- Important symbols: function declarations like `pmem_test()` and macro `nfit_test_watermark(x)`.
- Dependencies: kernel logging/export infrastructure.
- Integration role: ensures test modules can call known exported symbols and verify they came from the mocked test objects.
- Risks: macro-generated functions are simple but depend on consistent naming conventions (`x##_test`).
- Study notes: these watermarks are mostly for linkage sanity, not behavioral testing.

## `sources/bpf-next/tools/testing/radix-tree/Makefile`
- Purpose: userspace build recipe for radix-tree / xarray / maple test binaries.
- Important symbols/configuration: `TARGETS = main idr-test multiorder xarray maple`, `CORE_OFILES`, `OFILES`, generated header prerequisites, and special compilation of kernel library sources like `../../../lib/test_xarray.c`.
- Dependencies: `../shared/shared.mk`, generated headers, shared test support, kernel lib test sources.
- Integration role: assembles mixed userspace/kernellike test executables for data-structure regression and benchmarking.
- Risks: local generated-header dependencies and relative paths are fragile if tree layout changes.
- Study notes: `main` is the broad test driver; `idr-test` is a narrower dedicated executable.

## `sources/bpf-next/tools/testing/radix-tree/benchmark.c`
- Purpose: microbenchmark support for radix-tree insertion, tagging, iteration, and deletion patterns.
- Important symbols: `benchmark_iter()`, `benchmark_insert()`, `benchmark_tagging()`, `benchmark_delete()`, `benchmark_size()`, `benchmark()`.
- Dependencies: radix-tree API, `item_*` helpers from `test.h`, `clock_gettime()`.
- Integration role: supplements correctness tests with timing data across tree sizes and sparsity steps.
- Risks: benchmark results are synthetic and sensitive to host timing noise; `BENCHMARK` conditional loop scaling changes runtime characteristics.
- Study notes: tagged vs untagged iteration timing is the main comparison this file exposes.

## `sources/bpf-next/tools/testing/radix-tree/idr-test.c`
- Purpose: extensive userspace correctness, stress, and concurrency tests for IDR/IDA APIs, including embedded inclusion of kernel `test_ida.c`.
- Important symbols: many focused tests (`idr_alloc_test`, `idr_null_test`, `idr_u32_test`, `idr_find_test`, `ida_check_nomem`, `ida_thread_tests`, etc.), callbacks like `item_idr_free()`, and local `main()` fallback.
- Dependencies: IDR/IDA kernel APIs, `test.h`, pthreads/RCU helpers, and direct include of `../../../lib/test_ida.c` with module macros neutralized.
- Integration role: validates IDR/IDA semantics in a userspace harness, including edge IDs, NULL payloads, cyclic allocation, ENOMEM paths, and multithreaded races.
- Risks: intentionally stressful concurrent tests run for wall-clock time and may be nondeterministic if the harness has latent race bugs; includes kernel source directly, so interface drift matters.
- Study notes: `idr_find_test_1()` and thread-based IDA tests are the best places to study RCU-safety expectations under concurrent mutation.

## `sources/bpf-next/tools/testing/radix-tree/iteration_check.c`
- Purpose: race-oriented xarray iteration test with concurrent insertion, deletion, and tag propagation.
- Important symbols: worker threads `tagged_iteration_fn`, `untagged_iteration_fn`, `add_entries_fn`, `remove_entries_fn`, `tag_entries_fn`; helper `my_item_insert()`; entrypoint `iteration_test()`.
- Dependencies: pthreads, xarray APIs, RCU registration helpers, `test.h`.
- Integration role: stresses iterator retry/pause behavior under concurrent tree mutation, including multiorder entries via `max_order`.
- Risks: randomness/time-based execution means failures may be intermittent; relies on correct `xas_nomem()` retry handling and RCU barriers around pauses.
- Study notes: this file is specifically about iterator robustness, not item semantics; `xas_pause()` plus unlock/relock sequences are the core pattern.

## `sources/bpf-next/tools/testing/radix-tree/iteration_check_2.c`
- Purpose: focused regression test ensuring deletion of a tagged entry does not prematurely terminate an RCU xarray walk.
- Important symbols: `iterator()`, `throbber()`, `iteration_test2()`.
- Dependencies: pthreads, xarray APIs, `test.h`.
- Integration role: narrower than `iteration_check.c`; it encodes a specific historical iterator bug pattern with one persistent tagged entry at index 100 and a thrashed 0..99 range.
- Risks: also time-based and concurrent, so it validates liveness/coverage rather than deterministic sequence outputs.
- Study notes: the critical assertion is `xas.xa_index >= 100` after each marked walk.

## `sources/bpf-next/tools/testing/radix-tree/main.c`
- Purpose: primary userspace test runner for radix-tree/xarray coverage, combining regression tests, iteration stress, IDR/IDA suites, tag-copy checks, gang lookups, dynamic height checks, and benchmarks.
- Important symbols: helper suites like `gang_check()`, `dynamic_height_check()`, `copy_tag_check()`, `single_thread_tests()`, and `main()` option parsing (`-l`, `-s`, `-v`).
- Dependencies: `test.h`, `regression.h`, radix-tree/xarray helpers, benchmark module, RCU registration.
- Integration role: orchestrates nearly the full radix-tree test surface in one executable and prints seed/verbosity info for reproducibility.
- Risks: broad, long-running stateful harness; some loops expand heavily with `-l`; uses random seeds and timing, so reproducing failures depends on seed capture.
- Study notes: `copy_tag_check()` is a good semantic test for tag propagation correctness, while `single_thread_tests()` shows intended execution order and cleanup barriers between suites.
