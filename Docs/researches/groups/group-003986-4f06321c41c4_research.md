## `sources/bpf-next/lib/tests/list-test.c`
- Purpose: KUnit coverage for three kernel list families: doubly linked `list_head`, hashed `hlist_*`, and refcounted `klist`.
- Important symbols: `list_test_cases`, `hlist_test_cases`, `klist_test_cases`; helper structs `list_test_struct`/`hlist_test_struct`; global `node_count` and `last_node` plus callbacks `check_node()`/`check_delete_node()` for `klist`.
- Dependencies/config: uses `<kunit/test.h>`, `<linux/list.h>`, `<linux/klist.h>`, kernel allocators, and `kunit_test_suites(...)` to register three suites in one module.
- Integration role: exercises API contracts for initialization, insertion/removal, replacement/swap, movement/splicing/cutting, entry/iterator macros, and `klist` delayed deletion semantics via iterator-held refs.
- Risks/study notes: several tests explicitly disclaim concurrency or memory-order guarantees (`*_careful`, `hlist_unhashed_lockless`, `klist_remove`); assertions mostly validate local pointer topology and callback effects, not lockless correctness under races.

## `sources/bpf-next/lib/tests/liveupdate.c`
- Purpose: in-kernel test helper for the liveupdate object/FLB path; it registers synthetic FLBs against a file handler and validates preserve/retrieve/finish plumbing.
- Important symbols: `TEST_NFLBS`, `test_flbs[]`, `TEST_FLB_MAGIC_BASE`, `test_flb_ops`, `liveupdate_test_init()`, `liveupdate_test_register()`.
- Dependencies/config: includes public `linux/liveupdate.h` plus internal `../../kernel/liveupdate/luo_internal.h`; uses `guard(mutex)` from `<linux/cleanup.h>` and module ownership via `THIS_MODULE`.
- Integration role: `liveupdate_test_init()` probes for incoming preserved objects once, then `liveupdate_test_register()` attaches all FLBs to a caller-provided `struct liveupdate_file_handler` and checks duplicate registration returns `-EEXIST`.
- Risks/study notes: this is logging-heavy and stateful via static `initialized`; it assumes `argp->flb` points into `test_flbs[]` so pointer subtraction is meaningful, and it only reports unexpected incoming-data errors instead of failing hard.

## `sources/bpf-next/lib/tests/longest_symbol_kunit.c`
- Purpose: verifies kernel support for a maximum-length symbol name and that the symbol remains callable and discoverable through kallsyms.
- Important symbols: macro cascade `DI/DDI/...` creates `LONGEST_SYM_NAME`; `_Static_assert(sizeof(__stringify(LONGEST_SYM_NAME)) == KSYM_NAME_LEN)` enforces compile-time length; tests are `test_longest_symbol` and `test_longest_symbol_kallsyms`.
- Dependencies/config: uses KUnit, kprobes, and kallsyms; file header documents required Kconfig knobs such as `CONFIG_KPROBES=y` and `CONFIG_MODULES=y`.
- Integration role: first test calls the generated symbol directly; second resolves `kallsyms_lookup_name` indirectly via a kprobe, then looks up the long symbol by stringified name and invokes it.
- Risks/study notes: kallsyms test depends on kprobe registration succeeding and on `kallsyms_lookup_name` being reachable that way; failure path calls `KUNIT_FAIL` immediately.

## `sources/bpf-next/lib/tests/memcpy_kunit.c`
- Purpose: regression tests for `memcpy()`, `memmove()`, `memset()`, plus helper APIs `memset_after()` and `memset_startat()`.
- Important symbols: `struct some_bytes` provides a 32-byte union view with intentional padding; macros `check` and `compare` validate byte-exact layouts; slow tests are `memcpy_large_test`, `memmove_test`, `memmove_large_test`, `memmove_overlap_test`.
- Dependencies/config: KUnit plus slab/mm headers and random bytes; uses global buffers `larger_array`, `large_src`, `large_dst`, `large_zero`.
- Integration role: covers static initialization, direct assignment, partial overwrite, argument side-effect rules, overlapping `memmove`, large non-overlapping copies, and exhaustive-ish overlap windows with `next_step()`/`inner_loop()`.
- Risks/study notes: large tests are intentionally expensive and marked `KUNIT_CASE_SLOW`; correctness is bytewise and architecture-independent, but performance/path selection is only indirectly exercised.

## `sources/bpf-next/lib/tests/min_heap_kunit.c`
- Purpose: parameterized KUnit tests for `linux/min_heap.h`, covering both min-heap and max-heap behavior through different comparator callbacks.
- Important symbols: `struct min_heap_test_case`, `KUNIT_ARRAY_PARAM_DESC(min_heap, ...)`, `DEFINE_MIN_HEAP(int, min_heap_test)`, comparators `less_than`/`greater_than`, helper `pop_verify_heap()`.
- Dependencies/config: KUnit, `linux/min_heap.h`, random numbers; heap callbacks are passed through `struct min_heap_callbacks`.
- Integration role: tests `min_heapify_all_inline`, `min_heap_push_inline`, `min_heap_pop_push_inline`, and `min_heap_del_inline` on fixed and randomized data, reusing one verification path that checks monotonic pop order.
- Risks/study notes: tests validate ordering only, not callback swap hooks or allocation behavior; randomized cases use `get_random_u32()` without deterministic seeding.

## `sources/bpf-next/lib/tests/module/Makefile`
- Purpose: kbuild fragment for generating and compiling four kallsyms stress-test modules.
- Important symbols/config: `obj-$(CONFIG_TEST_KALLSYMS_[A-D])`, custom rule `quiet_cmd_gen_test_kallsyms`/`cmd_gen_test_kallsyms`, generated `targets += ... test_kallsyms_{a,b,c,d}.c`.
- Dependencies: generator script `$(src)/gen_test_kallsyms.sh`; config inputs `CONFIG_TEST_KALLSYMS_NUMSYMS` and `CONFIG_TEST_KALLSYMS_SCALE_FACTOR`.
- Integration role: each requested module source is auto-generated into `$(obj)` before compilation, so ABI/symbol volume is controlled by Kconfig rather than checked-in C.
- Risks/study notes: build output depends on shell script behavior and Kconfig values; missing or non-executable generator would break source generation rather than normal compilation.

## `sources/bpf-next/lib/tests/module/gen_test_kallsyms.sh`
- Purpose: generates C modules with many exported symbols to stress/test kallsyms behavior.
- Important symbols: `gen_num_syms()`, per-module emitters `gen_template_module_data_{a,b,c,d}()`, `FIRST_B_LOOKUP`, and the `case` on derived `TEST_TYPE`.
- Dependencies/config: consumes target path, symbol count, and scale factor from kbuild; writes sources under `lib/tests/module`.
- Integration role: module `a/c/d` emit exported globals `auto_test_<prefix>_%010d`; module `b` emits an `extern` to one `a` symbol and returns it from `auto_runtime_test()`, creating a reference/lookup scenario.
- Risks/study notes: script uses unquoted shell expansions and `sed`; generation logic is simple but sensitive to path naming conventions (`test_kallsyms_<type>.c`) and numeric inputs.

## `sources/bpf-next/lib/tests/overflow_kunit.c`
- Purpose: broad KUnit coverage for arithmetic overflow helpers, shift overflow detection, allocation saturation helpers, type-compatibility macros, and flex-array size helpers.
- Important symbols: large typed test tables via `DEFINE_TEST_ARRAY*`; macro-generated test functions `DEFINE_TEST_FUNC*`; shift checker `TEST_ONE_SHIFT`; allocator harness `DEFINE_TEST_ALLOC`; `DEFINE_FLEX_test`.
- Dependencies/config: KUnit/device support, `linux/overflow.h`, allocator APIs, `BITS_PER_LONG`, and compiler/version gates (`CONFIG_CC_IS_CLANG`, `__clang_major__`, `CONFIG_CC_HAS_COUNTED_BY`).
- Integration role: validates `check_{add,sub,mul}_overflow`, `wrapping_*`, `check_shl_overflow`, `size_{add,sub,mul}`, `flex_array_size`, `struct_size`, `overflows_type`, `castable_to_type`, and stack flex helpers against many boundary cases.
- Risks/study notes: heavy macro metaprogramming makes failures harder to localize; some cases are skipped for older Clang due to unwanted libcalls, so suite coverage is compiler-dependent.

## `sources/bpf-next/lib/tests/printf_kunit.c`
- Purpose: exhaustive formatting tests for kernel `vsnprintf`/`kvasprintf` and many `%p`-family kernel-specific format extensions.
- Important symbols: `do_test()` validates buffer boundaries, truncation, NUL termination, and return length; `__test()` runs each case with full, random-short, zero-sized, and `kvasprintf` paths; suite hooks `printf_suite_init/exit`.
- Dependencies/config: KUnit, printk/sprintf APIs, networking/socket types, RTC/time types, dentry/resource/bitmap/software-node helpers; behavior also depends on globals like `no_hash_pointers` and optional `CONFIG_SYMBOLIC_ERRNAME`.
- Integration role: covers numeric/string formatting, hashed pointers, resources/ranges, MAC/IP/UUID, dentry paths, time/date, bitmaps, page/GFP/vma flags, firmware nodes, fourcc, and error-pointer symbolic printing.
- Risks/study notes: several placeholders are intentionally empty (`symbol_ptr`, `kernel_ptr`, `addr`, `escaped_str`, `struct_va_format`, `struct_clk`, `netdev_features`), so the suite is not comprehensive despite breadth; pointer-hash tests may skip if CRNG is not initialized.

## `sources/bpf-next/lib/tests/randstruct_kunit.c`
- Purpose: verifies layout randomization and initializer correctness for `CONFIG_RANDSTRUCT`.
- Important symbols: macro families `DO_MANY_MEMBERS`, `check_pair`, `check_mismatch`; paired touched/untouched structs such as `randstruct_shuffled`, `randstruct_funcs_shuffled`, `randstruct_mixed_shuffled`, and container structs holding randomized members.
- Dependencies/config: KUnit plus compiler/layout attributes `__randomize_layout` and `__no_randomize_layout`; runtime gate in `randstruct_test_init()` skips when `CONFIG_RANDSTRUCT` is off.
- Integration role: compares `offsetof()` patterns between randomized and fixed structs, then validates named/unnamed designated initializers and whole-struct copy initializers preserve member values despite shuffled layout.
- Risks/study notes: “layout differs” tests can theoretically fail by chance if shuffle matches original order; deep function-pointer case is skipped for Clang due to a referenced LLVM issue.

## `sources/bpf-next/lib/tests/scanf_kunit.c`
- Purpose: tests `vsscanf` numeric parsing, field widths, delimiters, prefix edge cases, and `simple_strto*` helpers.
- Important symbols: generic driver `_test()`, numeric validators `check_{ull,ll,ulong,long,uint,int,ushort,short,uchar,char}`, deterministic pseudo-random helpers using `struct rnd_state`, and delimiter parameterization via `KUNIT_ARRAY_PARAM`.
- Dependencies/config: KUnit, `linux/prandom.h`, `linux/overflow.h`, string helpers, and heap buffers allocated in suite init.
- Integration role: exercises scalar scans across signed/unsigned sizes and bases, lists of eight numbers with delimiter and width variations, contiguous slicing by width, tricky `-`/`0x` prefix overflow cases, and `simple_strtoull/strtoll/strtoul/strtol`.
- Risks/study notes: coverage is numeric-centric only; random-value tests are deterministic because the PRNG state is explicitly seeded, which is good for reproducibility.

## `sources/bpf-next/lib/tests/seq_buf_kunit.c`
- Purpose: KUnit checks for `seq_buf` string-buffer API behavior, especially accounting and overflow state.
- Important symbols: tests around `seq_buf_init`, `DECLARE_SEQ_BUF`, `seq_buf_puts`, `seq_buf_putc`, `seq_buf_printf`, `seq_buf_get_buf`, `seq_buf_commit`, `seq_buf_clear`.
- Dependencies/config: KUnit and `linux/seq_buf.h`.
- Integration role: verifies initial state, used/remaining byte counts, string contents, overflow stickiness, and the manual write/commit workflow including negative commit causing overflow.
- Risks/study notes: tests assume the “visible string” stays truncated at the last safe NUL; they check API state but not concurrency or interaction with larger seq_file machinery.

## `sources/bpf-next/lib/tests/siphash_kunit.c`
- Purpose: self-test for SipHash and HalfSipHash implementations against published reference vectors.
- Important symbols: `test_key_siphash`, `test_key_hsiphash`, `test_vectors_siphash[]`, `test_vectors_hsiphash[]`, macro `chk(...)`, and single test `siphash_test`.
- Dependencies/config: KUnit, `linux/siphash.h`, architecture-dependent `BITS_PER_LONG` selection for HalfSipHash vectors/key layout.
- Integration role: validates aligned and intentionally unaligned buffer hashing for input lengths 0..63, then specialized fixed-arity helpers like `siphash_1u64`, `siphash_4u32`, `hsiphash_4u32`.
- Risks/study notes: this is correctness-only and tightly coupled to exact reference vectors; any algorithm/ABI change will fail loudly and specifically.

## `sources/bpf-next/lib/tests/slub_kunit.c`
- Purpose: fault-injection and invariant tests for the SLUB allocator, focusing on redzones, poisoning, RCU frees, destruction, and nolock allocation under perf overflow.
- Important symbols: `test_kmem_cache_create()` adds `SLAB_NO_USER_FLAGS` and `SLAB_SKIP_KFENCE`; global `slab_errors`; tests like `test_clobber_zone`, `test_kfree_rcu`, `test_krealloc_redzone_zeroing`, `test_kmalloc_kfree_nolock`.
- Dependencies/config: KUnit plus internal `../mm/slab.h`; conditional coverage under `!CONFIG_KASAN` and `CONFIG_PERF_EVENTS`; uses KASAN enable/disable hooks, RCU/workqueues, and perf overflow callbacks.
- Integration role: deliberately corrupts cache objects/freepointers/redzones, calls `validate_slab_cache()`, and asserts expected error counts; also checks that cache destruction after `kfree_rcu()` paths does not produce slab errors.
- Risks/study notes: highly environment-sensitive because it relies on allocator debug features and internal SLUB behavior; several tests skip when built-in or when perf/workqueue setup cannot support the scenario.

## `sources/bpf-next/lib/tests/stackinit_kunit.c`
- Purpose: validates compiler-driven automatic stack initialization and related legacy structleak-style protections by trying to exfiltrate uninitialized stack bytes.
- Important symbols: macro framework `DEFINE_TEST`/`DEFINE_TEST_DRIVER`; shared `check_buf`, `fill_start/target_start`, `fill_size/target_size`; many generated tests across scalars, arrays, structs, unions, and initialization styles.
- Dependencies/config: KUnit, compiler behavior, and config gates such as `CONFIG_INIT_STACK_NONE`; comments mention usage with `CONFIG_INIT_STACK_ALL_ZERO=y`.
- Integration role: each generated leaf function optionally fills a stack object with `FILL_BYTE`, then re-enters without fill and copies object bytes into `check_buf`; driver checks that no old fill pattern leaks out and that fill/target ranges align between calls.
- Risks/study notes: suite encodes expected failures/skips (`XFAIL`, `USER_PASS`, `BYREF_PASS`, `STRONG_PASS`) based on config/compiler limitations; it is intentionally sensitive to stack layout and optimizer behavior, so portability quirks are part of the test design.

## `sources/bpf-next/lib/tests/string_helpers_kunit.c`
- Purpose: tests `string_helpers` APIs for escaping/unescaping, human-readable size formatting, and ASCII case conversion.
- Important symbols: `test_string_unescape()`, `test_string_escape()`, `test_string_find_match()`, `string_get_size` harness macros, `test_upper_lower()`, large static expectation tables `strings`, `escape0`, `escape1`, `strings_upper`, `strings_lower`.
- Dependencies/config: KUnit, `linux/string_helpers.h`, random helper for one inplace-unescape flag selection.
- Integration role: compares exact transformed buffers and lengths for many flag combinations (`UNESCAPE_*`, `ESCAPE_*`), checks overflow-length reporting when output buffer is `NULL`, validates `string_get_size()` variants with and without spaces/“B”, and verifies `string_upper/lower`.
- Risks/study notes: escape coverage is table-driven and dense; correctness depends on subtle flag interactions like `ESCAPE_APPEND`, `ESCAPE_NA/NAP`, and octal-vs-hex priority, so this file is a good map of intended semantics.
