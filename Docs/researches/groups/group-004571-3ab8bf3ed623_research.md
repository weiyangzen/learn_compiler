## `sources/bpf-next/tools/testing/kunit/kunit_printer.py`
Purpose: tiny output helper for KUnit Python tools, centralizing conditional printing, timestamps, and ANSI coloring. Important symbols: `Printer`, `_color()`, `red/yellow/green()`, `color_len()`, plus shared instances `stdout` and `null_printer`.

Dependencies are only `datetime`, `sys`, and `typing`; color enablement depends on `output.isatty()`. Integration role is purely infrastructural for CLI UX and for tests that mock `Printer.print`. Risk/study note: `print_with_timestamp()` uses local wall-clock time and `color_len()` relies on `red('')`, so callers implicitly depend on current color policy.

## `sources/bpf-next/tools/testing/kunit/kunit_tool_test.py`
Purpose: broad unit/regression suite for the KUnit Python tooling stack: config parsing, KTAP parsing, kernel tree orchestration, JSON export, and CLI argument plumbing. Important symbols are the `KconfigTest`, `KUnitParserTest`, `LinuxSourceTreeTest`, `KUnitJsonTest`, `KUnitMainTest` classes, helper `StrContains`, and temp-dir setup via `setUpModule()/tearDownModule()`.

Dependencies span `unittest.mock`, temp files, subprocess/signal, and internal modules `kunit_config`, `kunit_parser`, `kunit_kernel`, `kunit_json`, `kunit`. Integration role is high-value behavioral locking: it codifies expected parser semantics for malformed logs, prefix stripping, skipped tests, crashes, JSON shape, and CLI-to-backend argument mapping. Risks/study notes: this file is the best visible specification for unseen modules; many assertions depend on exact log text and side effects like terminal reset, so small UX/output changes will break tests.

## `sources/bpf-next/tools/testing/kunit/mypy.ini`
Purpose: static type-check configuration for the KUnit Python tooling. Important config: `strict = True`, with `disable_error_code = type-arg` to tolerate older Python support where parametrized `subprocess.Popen[...]` syntax is unavailable.

Dependencies are `mypy` itself and the repo’s Python version policy. Integration role is enforcing relatively strong typing discipline in CI/local checks. Risk/study note: strict mode makes annotation drift expensive, but the explicit `type-arg` relaxation documents a compatibility constraint rather than a typing omission.

## `sources/bpf-next/tools/testing/kunit/qemu_config.py`
Purpose: shared schema for per-architecture QEMU launch metadata. Important symbol is frozen dataclass `QemuArchParams` with fields for Linux arch, required Kconfig fragment, QEMU binary arch, kernel image path, kernel cmdline, extra QEMU args, and optional `serial`.

Dependencies are standard `dataclasses` and `typing.List`. Integration role: every file under `qemu_configs/` instantiates this type, so it is effectively the ABI between architecture definitions and the launcher logic elsewhere. Risk/study note: `extra_qemu_params` is a mutable `List[str]` even though the dataclass is frozen; callers can still mutate the list object.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/alpha.py`
Purpose: QEMU parameters for Alpha KUnit boots. Important config: `linux_arch='alpha'`, serial console via `CONFIG_SERIAL_8250*`, kernel image `arch/alpha/boot/vmlinux`, cmdline `console=ttyS0`.

Dependency is `QemuArchParams`. Integration role is declarative arch registration consumed by launcher code. Risk/study note: empty `extra_qemu_params` means defaults must already be sufficient for Alpha emulation.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/arm.py`
Purpose: ARM KUnit-on-QEMU definition. Important config: `CONFIG_ARCH_VIRT`, PL010/PL011 serial console support, `qemu_arch='arm'`, zImage path, `console=ttyAMA0`, and `-machine virt`.

Dependency is the shared dataclass. Integration role is ensuring both kernel config and QEMU machine choice align. Risk/study note: serial config is intentionally redundant across PL010 and PL011, likely to cover varying virt console behavior.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/arm64.py`
Purpose: ARM64 variant of the QEMU launch definition. Important config: AMBA serial support, `qemu_arch='aarch64'`, compressed image path `arch/arm64/boot/Image.gz`, `-machine virt -cpu max`.

Dependency is `QemuArchParams`. Integration role mirrors the ARM file but with ARM64 image and CPU selection. Risk/study note: launcher/build code must know whether to boot compressed images directly.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/armeb.py`
Purpose: big-endian ARM QEMU definition. Important config adds `CONFIG_CPU_BIG_ENDIAN=y` on top of the ARM virt/serial settings.

Dependency is `QemuArchParams`. Integration role is testing endian-sensitive ARM configurations without separate launcher logic. Risk/study note: it still uses `linux_arch='arm'`, so consumers must distinguish by module chosen, not by `linux_arch` alone.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/i386.py`
Purpose: 32-bit x86 QEMU config. Important config: 8250 serial console, `qemu_arch='i386'`, kernel `arch/x86/boot/bzImage`, `console=ttyS0`.

Dependency is the shared config class. Integration role is the minimal non-UML x86 32-bit boot description. Risk/study note: no explicit machine/bios override means behavior depends on QEMU defaults.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/loongarch.py`
Purpose: LoongArch QEMU config with explicit shutdown support. Important config includes EFI stub disablement, generic PCI host, pvpanic device, serial drivers, ELF kernel path, and cmdline `console=ttyS0 kunit_shutdown=poweroff` with `-machine virt -device pvpanic-pci -cpu max`.

Dependency is `QemuArchParams`. Integration role is more specialized than most arch files because it encodes panic/shutdown signaling needs. Risk/study note: the extra QEMU device requirement means missing pvpanic support would break clean completion semantics.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/m68k.py`
Purpose: minimal m68k QEMU definition. Important config is just `CONFIG_VIRT=y`, kernel path `vmlinux`, `console=hvc0`, and `-machine virt`.

Dependency is `QemuArchParams`. Integration role is a stripped-down target definition. Risk/study note: this is one of the sparsest configs, so correctness depends heavily on kernel defaults outside this fragment.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/mips.py`
Purpose: big-endian 32-bit MIPS Malta config. Important config sets `CONFIG_32BIT`, `CONFIG_CPU_BIG_ENDIAN`, Malta board, 8250 serial, and power-reset support; QEMU args use `-M malta`.

Dependency is `QemuArchParams`. Integration role is aligning kernel board config with QEMU machine type. Risk/study note: inclusion of reset/syscon options suggests clean shutdown/reboot handling is necessary for test harnesses.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/mips64.py`
Purpose: big-endian 64-bit MIPS config. Important config adds `CONFIG_CPU_MIPS64_R2` and `CONFIG_64BIT`, with `qemu_arch='mips64'` and `-cpu 5KEc`.

Dependency is `QemuArchParams`. Integration role is the 64-bit counterpart to `mips.py`. Risk/study note: CPU/model pairing is explicit and could become fragile if QEMU or kernel support assumptions change.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/mips64el.py`
Purpose: little-endian 64-bit MIPS config. Important config swaps in `CONFIG_CPU_LITTLE_ENDIAN=y` and uses `qemu_arch='mips64el'`, retaining Malta and `5KEc`.

Dependency is `QemuArchParams`. Integration role is endian-variant coverage with otherwise shared topology. Risk/study note: same `linux_arch='mips'` caveat as other endian variants applies.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/mipsel.py`
Purpose: little-endian 32-bit MIPS config. Important config is the LE analogue of `mips.py`, again with Malta and serial/reset support.

Dependency is `QemuArchParams`. Integration role is providing 32-bit little-endian coverage. Risk/study note: because these config files differ mostly in embedded Kconfig text, drift between them is easy to miss.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/powerpc.py`
Purpose: 64-bit big-endian PowerPC/pseries config. Important config: `CONFIG_PPC64`, big-endian CPU, 8250 and HVC console, `qemu_arch='ppc64'`, `-M pseries -cpu power8`.

Dependency is `QemuArchParams`. Integration role is matching pseries guest expectations. Risk/study note: console choice is a bit mixed (`HVC_CONSOLE` plus `console=ttyS0`), so launcher/output behavior depends on actual guest wiring.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/powerpc32.py`
Purpose: 32-bit PowerPC config aimed at beige G3 emulation. Important config enables `CONFIG_PPC32`, big endian, CUDA and PMAC Zilog serial console; QEMU uses `-M g3beige -cpu max`.

Dependency is `QemuArchParams`. Integration role is covering a distinct machine family rather than just a bitness change. Risk/study note: cmdline still says `console=ttyS0`, which may be non-obvious alongside Zilog console config.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/powerpcle.py`
Purpose: 64-bit little-endian PowerPC config. Important config sets `CONFIG_PPC64`, `CONFIG_CPU_LITTLE_ENDIAN`, and `CONFIG_HVC_CONSOLE`, with pseries/power8 QEMU args.

Dependency is `QemuArchParams`. Integration role is endian coverage for ppc64. Risk/study note: fewer explicit serial Kconfig lines than big-endian variant implies stronger reliance on defaults.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/riscv.py`
Purpose: RISC-V 64 QEMU definition with required OpenSBI firmware detection. Important symbols/config are `OPENSBI_FILE`, `OPENSBI_PATH`, import-time `os.path.isfile()` gate, and `QEMU_ARCH` using `-bios`, `-machine virt`, `-cpu rv64`.

Dependencies include `os`, `sys`, and the shared config class. Integration role is both declaring config and hard-failing early if firmware is unavailable. Risk/study note: `sys.exit()` at import time is a strong side effect that can break tooling just by importing arch metadata.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/riscv32.py`
Purpose: 32-bit RISC-V config. Important config enables RV32I and virt board settings, uses `qemu_arch='riscv32'`, image `arch/riscv/boot/Image`, and `-machine virt`.

Dependency is `QemuArchParams`. Integration role is the RV32 counterpart without OpenSBI handling code. Risk/study note: unlike `riscv.py`, there is no firmware existence check here, so boot prerequisites differ by module.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/s390.py`
Purpose: s390x QEMU config. Important config sets expert tuning, ZEC12, NUMA, and modules; QEMU args specify `s390-ccw-virtio` and `-cpu qemu`.

Dependency is `QemuArchParams`. Integration role is bringing up a mainframe-style guest with matching machine type. Risk/study note: enabling `CONFIG_MODULES=y` is notable because most other test kernels look more minimal.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/sh.py`
Purpose: SuperH QEMU config with custom serial routing. Important config selects SH7751R/R2D board settings, uses `console=ttySC1`, overrides `serial='null'`, and passes `-serial mon:stdio`.

Dependency is `QemuArchParams`. Integration role is the only visible config using the optional `serial` field to change launcher behavior. Risk/study note: serial output handling is special here; consumers that ignore `serial` will likely break this target.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/sparc.py`
Purpose: 32-bit SPARC config. Important config disables `CONFIG_KUNIT_FAULT_TEST`, enables SUNZILOG serial console, uses zImage path, and cmdline includes `mem=256M` with matching `-m 256`.

Dependency is `QemuArchParams`. Integration role is explicitly constraining memory and disabling a test feature for this arch. Risk/study note: this file shows arch-specific test exclusions can live in Kconfig fragments, not in higher-level logic.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/sparc64.py`
Purpose: 64-bit SPARC config. Important config enables PCI and SUNSU serial console, uses `arch/sparc/boot/image`, and adds `kunit_shutdown=poweroff` on the kernel cmdline.

Dependency is `QemuArchParams`. Integration role is the SPARC64 boot recipe with explicit shutdown semantics. Risk/study note: lowercase `image` path differs from other arch naming conventions and is easy to mistype elsewhere.

## `sources/bpf-next/tools/testing/kunit/qemu_configs/x86_64.py`
Purpose: 64-bit x86 QEMU config. Important config is minimal 8250 serial support plus `extra_qemu_params=['-bios', 'qboot.rom']`, with an inline note that qboot is faster and less disruptive than SeaBIOS.

Dependency is `QemuArchParams`. Integration role is likely the default non-UML fast path. Risk/study note: `qboot.rom` availability becomes an external dependency that the config does not validate.

## `sources/bpf-next/tools/testing/kunit/run_checks.py`
Purpose: local meta-check runner for KUnit tooling changes. Important symbols/config: `commands` map, optional `necessary_deps`, 5-minute `TIMEOUT`, `run_cmd()`, and threaded `main()` that runs tests/type checks concurrently.

Dependencies include `concurrent.futures`, `subprocess`, `shutil.which`, and the tool directory as `cwd`. Integration role is lightweight developer automation rather than production logic. Risks/study notes: `main()` rejects all argv, output is only shown on failure, and task names are tied to literal command strings so renames drift easily.

## `sources/bpf-next/tools/testing/memblock/Makefile`
Purpose: build recipe for the userspace memblock simulator/test harness. Important configuration: sanitizer-heavy `CFLAGS/LDFLAGS`, `TARGETS = main`, assembled object lists for simulator dependencies and test suites, optional `BUILD=32`, and generated symlink targets for kernel headers/source.

Dependencies are local stub headers, `../../../mm/memblock.c`, `../../lib` via `vpath`, and `scripts/Makefile.include`. Integration role is bridging kernel source into a standalone userspace executable without copying the implementation. Risks/study notes: the build depends on symlink creation and host `libasan`; cleaning removes symlinks, and `32BIT_PHYS_ADDR_T` is advertised in help but not directly visible in this file’s flags.

## `sources/bpf-next/tools/testing/memblock/asm/dma.h`
Purpose: empty stub header to satisfy include resolution for the userspace simulator. Important symbols: none.

Dependency role is purely build compatibility. Risk/study note: any future test coverage that genuinely needs DMA declarations will fail silently at compile or runtime until this stub is expanded.

## `sources/bpf-next/tools/testing/memblock/internal.h`
Purpose: userspace shim layer for memblock internals expected by kernel `memblock.c`. Important items include `memblock_debug`, `pr_warn_ratelimited`, dummy `struct page`, stubbed helpers like `page_address()`, `virt_to_page()`, `memblock_free_pages()`, `accept_memory()`, `deferred_pages_enabled()`, `kasan_reset_tag()`, and `__SetPageReserved`.

Dependencies are kernel types/macros brought in elsewhere. Integration role is critical ABI scaffolding that lets the kernel allocator code compile in userspace while neutering irrelevant VM behaviors. Risks/study notes: this file defines global `mirrored_kernelcore = false` in a header, duplicates `for_each_valid_pfn`, and uses `BUG()` in stubs, so ODR/build hygiene and accidental call paths matter.

## `sources/bpf-next/tools/testing/memblock/lib/slab.c`
Purpose: minimal slab-state shim for the simulator. Important symbols: global `enum slab_state slab_state` and `slab_is_available()` returning `slab_state >= UP`.

Dependency is `<linux/slab.h>` for the enum/type definitions. Integration role is satisfying memblock or test code that queries slab readiness. Risk/study note: global state is exposed with no initialization shown here, so test harness setup elsewhere must establish a sensible default.

## `sources/bpf-next/tools/testing/memblock/linux/kernel.h`
Purpose: wrapper header that redirects `linux/kernel.h` includes to the simulator’s mixed userspace/kernel header set. Important detail is inclusion of the real tool-copy kernel header plus errno, string, printk, linkage, kconfig, and ctype wrappers.

Dependencies are the surrounding stub header tree. Integration role is include-path interposition so unmodified kernel sources can compile. Risk/study note: ordering of wrapped includes can subtly affect macro/type availability.

## `sources/bpf-next/tools/testing/memblock/linux/kmemleak.h`
Purpose: no-op kmemleak API shim. Important symbols are empty inline stubs for `kmemleak_free_part_phys`, `kmemleak_alloc_phys`, and `dump_stack`.

Dependencies are kernel scalar types like `phys_addr_t`, `size_t`, `gfp_t`. Integration role is allowing memblock code to call tracing/debug hooks without linking real kmemleak support. Risk/study note: debugging signal is intentionally discarded, so failures involving these paths will be harder to diagnose.

## `sources/bpf-next/tools/testing/memblock/linux/memory_hotplug.h`
Purpose: stubbed memory-hotplug header with minimal NUMA/movable-node support. Important symbols are external `movable_node_enabled` and inline `movable_node_is_enabled()`.

Dependencies are `linux/numa.h`, `pfn.h`, `cache.h`, and `types.h`. Integration role is to satisfy memblock interfaces that gate behavior on movable nodes. Risk/study note: actual storage for `movable_node_enabled` must exist elsewhere or linking will fail.

## `sources/bpf-next/tools/testing/memblock/linux/mmzone.h`
Purpose: reduced `mmzone` model for the simulator. Important symbols: `for_each_online_pgdat`, `enum zone_type`, pageblock constants, `struct zone`, and `pg_data_t` with `node_zones`.

Dependencies include atomics and memory hotplug stubs. Integration role is providing just enough zone/pgdat structure for memblock accounting APIs to compile. Risk/study note: there is only `__MAX_NR_ZONES`; any code expecting specific zone indices or richer pgdat fields is out of scope.

## `sources/bpf-next/tools/testing/memblock/linux/mutex.h`
Purpose: dummy mutex/guard abstraction for code paths that expect lock primitives. Important symbols: `DEFINE_MUTEX(name)`, `dummy_mutex_guard()`, and `guard(mutex)` macro expansion.

Dependencies: none beyond preprocessor usage. Integration role is compile-time adaptation of kernel lock annotations/patterns. Risk/study note: this provides no synchronization; it only preserves syntax.

## `sources/bpf-next/tools/testing/memblock/linux/printk.h`
Purpose: redirect kernel logging macros to `printf` for userspace tests. Important config: `#define printk printf`, aliases for `pr_info/pr_debug/pr_cont/pr_err/pr_warn`, and GCC diagnostic suppression for format mismatches.

Dependencies are `<stdio.h>` and `<asm/bug.h>`. Integration role is surfacing memblock/kernel logging in simulator output without altering upstream code. Risk/study note: the pragma block uses `push` twice with no visible `pop`, which looks like a typo and could leak diagnostic state.

## `sources/bpf-next/tools/testing/memblock/linux/string_helpers.h`
Purpose: intentionally empty stub to satisfy includes. Important note is the comment that `string_get_size()` is not needed by these tests.

Dependencies: none functional. Integration role is preventing build breakage from unused includes. Risk/study note: if tested code starts using string-helper APIs, this header will stop being sufficient.

## `sources/bpf-next/tools/testing/memblock/main.c`
Purpose: executable entry point for the memblock simulator test suite. Important flow: `parse_args()`, then sequentially run `memblock_basic_checks`, `memblock_alloc_checks`, `memblock_alloc_helpers_checks`, `memblock_alloc_nid_checks`, and `memblock_alloc_exact_nid_checks`.

Dependencies are the test headers under `tests/`. Integration role is simple orchestration; all real coverage lives in the test modules. Risk/study note: failures presumably abort inside assertion macros; `main()` itself has no error handling.

## `sources/bpf-next/tools/testing/memblock/mmzone.c`
Purpose: minimal implementation backing the `linux/mmzone.h` stubs. Important symbols: `first_online_pgdat()` and `next_online_pgdat()` always return `NULL`, and `atomic_long_set()` is an empty stub.

Dependencies are the stub `linux/mmzone.h`. Integration role is satisfying link requirements for code that references pgdat iteration or atomics. Risk/study note: any runtime behavior depending on actual online nodes or atomic accounting is intentionally disabled.

## `sources/bpf-next/tools/testing/memblock/tests/alloc_api.c`
Purpose: exhaustive behavioral tests for `memblock_alloc()` and `memblock_alloc_raw()` across top-down and bottom-up allocation modes. Important symbols include `alloc_test_flags`, `get_memblock_alloc_name()`, `run_memblock_alloc()`, dozens of scenario checks, and `memblock_alloc_checks_internal()`.

Dependencies are the common memblock test harness (`setup_memblock`, `ASSERT_*`, `run_top_down`, `dummy_physical_memory_*`) plus real memblock allocation APIs from linked kernel code. Integration role is validating region placement, merge behavior, accounting (`cnt`, `total_size`), and raw-vs-zeroed memory semantics. Risks/study notes: this file is effectively a spec for allocator heuristics; assertions depend heavily on region ordering and exact alignment behavior.

## `sources/bpf-next/tools/testing/memblock/tests/alloc_api.h`
Purpose: header exposing the alloc test suite entry point. Important symbol: `int memblock_alloc_checks(void);`

Dependency is `common.h`. Integration role is allowing `main.c` to call the suite. Risk/study note: no per-scenario exports, so file-level reuse is intentionally minimal.

## `sources/bpf-next/tools/testing/memblock/tests/alloc_exact_nid_api.c`
Purpose: tests specifically for `memblock_alloc_exact_nid_raw()`, especially NUMA-constrained semantics. Important items are `FUNC_NAME`, shared `node_fractions[]`, top-down/bottom-up NUMA scenario checks, and the public drivers `__memblock_alloc_exact_nid_numa_checks()` and `memblock_alloc_exact_nid_checks()`.

Dependencies include `alloc_nid_api.h` for shared range checks and the common test harness for NUMA memory setup. Integration role is separating “exact node” expectations from the fallback-permitted `alloc_nid` behavior. Risks/study notes: unlike `alloc_nid_api.c`, these tests generally expect no fallback outside the requested node; that distinction is central when studying memblock NUMA policy.

## `sources/bpf-next/tools/testing/memblock/tests/alloc_exact_nid_api.h`
Purpose: interface and NUMA-conditional wrapper for exact-NID tests. Important symbols: `memblock_alloc_exact_nid_checks()`, `__memblock_alloc_exact_nid_numa_checks()`, and inline `memblock_alloc_exact_nid_numa_checks()` that compiles to no-op when `CONFIG_NUMA` is absent.

Dependency is `common.h` and the `CONFIG_NUMA` preprocessor contract. Integration role is hiding NUMA feature gating from callers. Risk/study note: the wrapper ignores the callee’s return value and always returns `0`.

## `sources/bpf-next/tools/testing/memblock/tests/alloc_helpers_api.c`
Purpose: tests helper allocator `memblock_alloc_from()`, focusing on minimum-address handling rather than exact range fitting. Important symbols are the scenario checks for aligned/misaligned `min_addr`, top-down/bottom-up fallback behavior, and `memblock_alloc_helpers_checks()`.

Dependencies are the common harness plus `memblock_alloc_from()`. Integration role is documenting that the helper prioritizes successful allocation over strict respect for `min_addr` when space constraints force fallback. Risks/study notes: these tests encode a nuanced API contract that differs from stricter range-based allocators.

## `sources/bpf-next/tools/testing/memblock/tests/alloc_helpers_api.h`
Purpose: public declaration for helper-allocation tests. Important symbol: `int memblock_alloc_helpers_checks(void);`

Dependency is `common.h`. Integration role is simple suite registration from `main.c`. Risk/study note: no conditional compilation or extra metadata here.

## `sources/bpf-next/tools/testing/memblock/tests/alloc_nid_api.c`
Purpose: large test matrix for `memblock_alloc_try_nid`, `memblock_alloc_try_nid_raw`, and exact-range reuse via shared flagging. Important symbols are `alloc_nid_test_flags`, `get_memblock_alloc_nid_name()`, `run_memblock_alloc_nid()`, `node_fractions[]`, the range-test driver `memblock_alloc_nid_range_checks()`, NUMA driver `__memblock_alloc_nid_numa_checks()`, and top-level `memblock_alloc_nid_checks()`.

Dependencies are the common harness, NUMA setup helpers, and the linked memblock allocator implementations. Integration role is the most detailed visible specification of fallback behavior: exact-NID requests can degrade to `NUMA_NO_NODE`, top-down and bottom-up policies differ, and raw/exact flags alter both memory-content assertions and API selection. Risks/study notes: the file is dense but valuable; many scenarios hinge on reserved-region ordering and on the distinction between “requested node” vs “first/last fitting node after fallback.”

## `sources/bpf-next/tools/testing/memblock/tests/alloc_nid_api.h`
Purpose: declarations and NUMA-conditional wrapper for NID allocator tests. Important symbols: `memblock_alloc_nid_checks()`, `memblock_alloc_exact_nid_range_checks()`, `__memblock_alloc_nid_numa_checks()`, and inline `memblock_alloc_nid_numa_checks()`.

Dependency is `common.h` and `CONFIG_NUMA`. Integration role is exposing the suite while hiding optional NUMA execution behind preprocessor guards. Risk/study note: like the exact-NID header, the wrapper discards callee return values and normalizes to `0`.
