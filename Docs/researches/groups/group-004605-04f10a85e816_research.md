## `sources/bpf-next/tools/testing/selftests/bpf/trace_helpers.c`
- Purpose: shared selftest utility layer for kernel symbol lookup, trace pipe reading, uprobe offset calculation, build-id extraction, and enumeration of traceable kernel/user symbols.
- Important symbols/config: global cached `ksyms` guarded by `ksyms_mutex`; `load_kallsyms*_local()`, `ksym_search*_local()`, `kallsyms_find()`, `get_uprobe_offset()`, `get_rel_offset()`, `read_build_id()`, `bpf_get_ksyms()`, `bpf_get_addrs()`. `TRACEFS_PIPE`/`DEBUGFS_PIPE` select tracing mount paths; `PROCMAP_QUERY` branch enables newer VMA ioctl path, with `/proc/self/maps` fallback.
- Dependencies/integration: uses `/proc/kallsyms`, tracing filesystem files, `/proc/self/maps`, `libelf`/`gelf`, libbpf internals (`libbpf_ensure_mem`, `libbpf_get_error`), and libbpf hashmap helpers. `bpf_get_ksyms()` cross-references `available_filter_functions` with sorted kallsyms and de-duplicates via hashmap before handing filtered names to tests.
- Risks: `ksym_cmp()` subtracts addresses and returns `int`, so extreme address deltas could truncate comparator results; `ksym_search_local()` dereferences `syms[start]` in the range-check path and assumes search bounds remain valid; parsing relies on kernel file formats and GNU build-id note layout. There is also architecture-specific PPC64 ABIv2 entry-point handling in `get_uprobe_offset()`, so probe offsets are ABI-sensitive.
- Study notes: good file to understand how selftests bridge user-space test runners with kernel tracing metadata and how LTO `.llvm.<hash>` suffixes are normalized for symbol matching.

## `sources/bpf-next/tools/testing/selftests/bpf/trace_helpers.h`
- Purpose: public interface for the trace helper utilities plus small portability macros.
- Important symbols/config: `SYS_PREFIX` varies by architecture for syscall symbol naming; `ALIGN` helpers; `struct ksym`, `struct ksyms`; function-pointer typedefs `ksym_cmp_t` and `ksym_search_cmp_t`; exported APIs for kallsyms loading/search, trace pipe reading, offset/build-id helpers, and filtered symbol/address collection.
- Dependencies/integration: includes `bpf/libbpf.h`; consumers use this header to share symbol-cache structures with `trace_helpers.c`.
- Risks/study notes: `struct ksym.addr` is `long`, so callers implicitly depend on host word size matching expected address width. This header is the contract for many tracing selftests.

## `sources/bpf-next/tools/testing/selftests/bpf/unpriv_helpers.c`
- Purpose: helper for deciding whether unprivileged BPF selftests should run.
- Important symbols/config: `open_config()` tries `/boot/config-$(uname -r)` then `/proc/config.gz`; `config_contains()` scans gzipped kernel config; `cmdline_contains()` scans `/proc/cmdline`; `get_mitigations_off()` checks `mitigations=off` or `CONFIG_CPU_MITIGATIONS=y`; `get_unpriv_disabled()` combines sysctl state with mitigation checks.
- Dependencies/integration: uses zlib `gz*` APIs, `uname`, `/proc/sys/kernel/unprivileged_bpf_disabled`, kernel config files, and boot cmdline. Test harnesses can gate unprivileged runs by calling a single boolean helper.
- Risks: `cmdline_contains()` compares with `strncmp(c, pat, strlen(c))`, which is prefix-oriented in the wrong direction and may match unexpectedly when token lengths differ. The code intentionally fails closed: unknown mitigation status disables unpriv tests.
- Study notes: useful for understanding environmental assumptions behind BPF unprivileged verifier coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/unpriv_helpers.h`
- Purpose: minimal declaration header for unprivileged-test gating.
- Important symbols/config: `UNPRIV_SYSCTL` string constant and `get_unpriv_disabled()`.
- Dependencies/integration: included by tests that need to skip/fail based on host kernel policy.
- Risks/study notes: small but central to keeping policy-sensitive tests deterministic.

## `sources/bpf-next/tools/testing/selftests/bpf/uprobe_multi.c`
- Purpose: stress/fixture binary for multi-uprobe and USDT selftests, generating very large numbers of weak probe targets and probe sites.
- Important symbols/config: macro families `F10`/`F100`/`F1000`/`F10000` expand into 50k weak functions `uprobe_multi_func_*`; `bench()` calls all of them; `PROBE*` macros emit 50k `STAP_PROBE(test, usdt)` sites in `usdt()`. `trigger_uprobe()` pages build-id memory in or out around `build_id_start`/`build_id_end` with `madvise`, `mincore`, `MADV_POPULATE_READ`, and `MADV_PAGEOUT`.
- Dependencies/integration: depends on SystemTap `sdt.h`, runtime VM syscalls, and external linker-provided build-id symbols. `main()` exposes modes `bench`, `usdt`, `uprobe-paged-out`, `uprobe-paged-in` for selftests to invoke.
- Risks: macro expansion intentionally creates a huge binary and compile load; `MADV_PAGEOUT` behavior is kernel-dependent and polled heuristically. Probe correctness depends on build-id residency and weak symbol resolution semantics.
- Study notes: this file is a synthetic workload generator rather than production logic; it targets attach-scaling and build-id/paged-out uprobe corner cases.

## `sources/bpf-next/tools/testing/selftests/bpf/uptr_test_common.h`
- Purpose: shared type definitions for tests around `__uptr`/`__kptr`-annotated user/kernel pointers in BPF-visible structs.
- Important symbols/config: `MAGIC_VALUE`, `PAGE_SIZE`; under `__BPF__`, dummy forward references suppress unwanted forward-BTF generation; otherwise `__uptr`/`__kptr` are empty host-side markers. Key structs are `user_data`, `nested_udata`, `value_type`, `value_lock_type`, `large_data`, `large_uptr`, `empty_data`, `empty_uptr`, and `kstruct_uptr`.
- Dependencies/integration: relies on BPF-side annotations and visible `struct bpf_spin_lock` / `struct cgroup` types from surrounding compilation context. Tests likely use these layouts for verifier/BTF pointer annotation checks.
- Risks: correctness is entirely layout-driven; even minor field changes alter BTF/verifier expectations. Host-side empty macro definitions mean annotation semantics only exist in BPF compilation mode.
- Study notes: this header is about schema shape, not behavior; read it together with BPF-side tests that consume these structs.

## `sources/bpf-next/tools/testing/selftests/bpf/urandom_read.c`
- Purpose: executable test fixture that reads `/dev/urandom` and triggers a mix of executable-local and shared-library USDT probes, including semaphore and versioned-symbol cases.
- Important symbols/config: declares external probe functions from `urandom_read_aux.c` and shared libs, versioned API aliases via `COMPAT_VERSION`, defines `urand_read_with_sema_semaphore` in `.probes`, and loops in `urandom_read()`. `main()` optionally reports PID repeatedly until parent closes stdout, synchronized through `SIGPIPE`.
- Dependencies/integration: uses SystemTap `sdt.h`, libbpf internal symbol-version macros, shared libraries `urandom_read_lib1/2`, `/dev/urandom`, and signal handling. It is clearly designed for tracing harnesses that need a live PID before attaching.
- Risks: probe sequencing and version-symbol expectations depend on linker/version-script behavior outside this snippet. The PID handshake closes stdout intentionally, so any harness must tolerate broken-pipe signaling.
- Study notes: good entry point for selftests covering USDT in main binary vs shared libs and symbol-version attach logic.

## `sources/bpf-next/tools/testing/selftests/bpf/urandom_read_aux.c`
- Purpose: tiny helper TU contributing one semaphore-less executable-local USDT probe function.
- Important symbols/config: `urand_read_without_sema()` wraps `STAP_PROBE3(urand, read_without_sema, ...)`.
- Dependencies/integration: linked into `urandom_read.c` executable; depends only on `sdt.h`.
- Risks/study notes: intentionally minimal, useful as a control case against semaphore-backed probes.

## `sources/bpf-next/tools/testing/selftests/bpf/urandom_read_lib1.c`
- Purpose: shared-library side of the urandom USDT/versioning test, providing a semaphore-backed USDT and multiple symbol versions.
- Important symbols/config: `_SDT_HAS_SEMAPHORES`, `.probes` semaphore symbol `urandlib_read_with_sema_semaphore`, `urandlib_read_with_sema()`, versioned `urandlib_api_v1`/`urandlib_api_v2`, and dual-version `urandlib_api_sameoffset`.
- Dependencies/integration: uses `sdt.h` and libbpf internal macros `COMPAT_VERSION`/`DEFAULT_VERSION`; linked as a shared object consumed by `urandom_read`.
- Risks: symbol version resolution and “same offset” behavior are linker/ELF specific. Tests likely depend on both versioned aliases and probe note emission being stable.
- Study notes: this file is mainly ABI surface for tracing/version attach tests.

## `sources/bpf-next/tools/testing/selftests/bpf/urandom_read_lib2.c`
- Purpose: companion shared-library TU exposing a semaphore-less USDT probe.
- Important symbols/config: `urandlib_read_without_sema()` emits `STAP_PROBE3(urandlib, read_without_sema, ...)`.
- Dependencies/integration: linked with `urandom_read` alongside lib1 to provide contrast between semaphore and non-semaphore probes in shared objects.
- Risks/study notes: minimal control case; useful to compare against lib1 behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/usdt.h`
- Purpose: standalone macro library for defining and triggering USDTs, including semaphore-less, implicit-semaphore, and explicit-semaphore variants, while emitting `.note.stapsdt` metadata compatible with SystemTap/BPF tooling.
- Important symbols/config: public APIs `USDT`, `USDT_WITH_SEMA`, `USDT_IS_ACTIVE`, `USDT_DEFINE_SEMA`, `USDT_DECLARE_SEMA`, `USDT_SEMA_IS_ACTIVE`, `USDT_WITH_EXPLICIT_SEMA`; version macros `USDT_MAJOR_VERSION` etc; architecture-tuned `USDT_ARG_CONSTRAINT` and `USDT_NOP`; heavy internal macro layer for operand counting, inline asm note emission, semaphore placement in `.probes`, and argument encoding.
- Dependencies/integration: pure header, but tightly coupled to compiler inline-asm behavior, ELF note format, tracer expectations, and per-arch operand syntax. It can be used from C and C++, with special signedness machinery for C++.
- Risks: correctness is compiler- and architecture-sensitive; subtle macro branches handle `__VA_OPT__`, register aliases, array arguments, hidden symbol visibility, and note relocations. Explicit warnings in comments note races around activity checks and inability to safely share semaphores across binaries/shared libraries.
- Study notes: this is the ABI-defining file for userspace probe metadata; study the `__usdt_probe` macro and `.note.stapsdt` layout if attach failures or operand decoding bugs matter.

## `sources/bpf-next/tools/testing/selftests/bpf/usdt_1.c`
- Purpose: x86_64-only test TU defining a USDT site with a forced single-byte NOP encoding.
- Important symbols/config: overrides `USDT_NOP` before including `usdt.h`; `usdt_1()` is 16-byte aligned and emits `USDT(optimized_attach, usdt_1)`.
- Dependencies/integration: relies on `usdt.h`; likely paired with attach-optimization tests that care about exact NOP size/layout.
- Risks/study notes: only builds on `__x86_64__`; probe-site encoding is the whole point.

## `sources/bpf-next/tools/testing/selftests/bpf/usdt_2.c`
- Purpose: x86_64-only counterpart using the default two-instruction nop/nop5 sequence from `usdt.h`.
- Important symbols/config: `usdt_2()` is 16-byte aligned and emits `USDT(optimized_attach, usdt_2)`.
- Dependencies/integration: paired with `usdt_1.c` to compare attach behavior across different probe-site NOP encodings.
- Risks/study notes: useful for studying how optimized attach logic handles different nop footprints.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_and.c`
- Purpose: verifier/JIT test-case table fragment covering `BPF_ATOMIC_AND` semantics with and without `BPF_FETCH`, for 64-bit and 32-bit widths.
- Important symbols/config: uses `BPF_ATOMIC_OP`, `BPF_ST_MEM`, `BPF_LDX_MEM`, and jump assertions over stack-resident values. Cases explicitly check source-register clobbering rules and one case preserves `R0` to guard against an x86 JIT regression.
- Dependencies/integration: not standalone C; these initializer blocks plug into a larger verifier test harness that interprets `.insns`, `.result`, and optional metadata.
- Risks/study notes: demonstrates that non-fetch atomic ops must leave source reg intact, while fetch forms return old value in the source reg and should zero-extend correctly in 32-bit mode.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_bounds.c`
- Purpose: focused verifier test for range propagation through `atomic_fetch_add`.
- Important symbols/config: initializes stack slot to known zero via `STX` instead of `ST_MEM`, performs `BPF_ADD | BPF_FETCH`, then uses the returned value in a back-edge check. `.result_unpriv = REJECT` expects unprivileged back-edge rejection.
- Dependencies/integration: harness-driven verifier case.
- Risks/study notes: the comment explains a subtle verifier implementation detail: storing immediate zero with `BPF_ST_MEM` does not set the same stack-slot type information as storing from a register.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_cmpxchg.c`
- Purpose: verifier coverage for `BPF_CMPXCHG` in 64-bit and 32-bit modes, plus pointer-leakage and register-initialization edge cases.
- Important symbols/config: smoke tests validate compare-fail and compare-success paths; negative tests cover uninitialized source reg, width mismatch, zero-extension of 32-bit results, and use of pointer-like values in `R0` across privileged/unprivileged modes.
- Dependencies/integration: initializer fragment for verifier harness with `.errstr`, `.result_unpriv`, and flags like `F_NEEDS_EFFICIENT_UNALIGNED_ACCESS`.
- Risks: many cases encode verifier pointer-provenance rules, not just atomic semantics. The unprivileged failures around “R0 leaks addr into mem” are easy to misread unless you track pointer-valued stack contents carefully.
- Study notes: strong file for understanding `cmpxchg`’s special register convention: compare value comes from `R0`, old value is returned in `R0`.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_fetch.c`
- Purpose: broad fetch-atomic verifier coverage: pointer-leakage scenarios plus a macro-generated matrix of fetch operations across source/destination registers.
- Important symbols/config: first four tests use map FDs, stack stores, and `BPF_AND | BPF_FETCH` to verify leakage handling via stack and return value; `__ATOMIC_FETCH_OP_TEST` expands cases for `ADD`, `AND`, `OR`, `XOR`, and `XCHG` across several register combinations.
- Dependencies/integration: depends on harness fixups such as `.fixup_map_array_48b`.
- Risks: some failures are verifier size/provenance failures rather than arithmetic failures, especially the 32-bit pointer-fill cases. Macro-generated case names have a small typo (`src=#dst_reg`) but the semantic coverage is clear.
- Study notes: this file is useful for cross-checking register-allocation invariants across atomic fetch forms.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_fetch_add.c`
- Purpose: verifier tests specific to `BPF_ATOMIC_FETCH_ADD`.
- Important symbols/config: smoke tests for 64-bit and 32-bit stack targets, then negative cases for frame-pointer-as-source, uninitialized source/destination regs, and writes into kernel memory from tracing context.
- Dependencies/integration: harness uses `.prog_type`, `.expected_attach_type`, and `.kfunc`/`BPF_TRACE_FENTRY` metadata on the kernel-memory case.
- Risks/study notes: the rejection messages show layering of verifier checks: some failures report address leaks or read-init issues before the more intuitive “cannot modify R10/kernel memory” explanation.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_invalid.c`
- Purpose: compact negative-test generator for atomic ops through non-pointer registers.
- Important symbols/config: macro `__INVALID_ATOMIC_ACCESS_TEST(op)` instantiates rejection cases for `ADD`, `AND`, `OR`, `XOR`, `XCHG`, and `CMPXCHG`, all expecting `"R1 invalid mem access 'scalar'"`.
- Dependencies/integration: harness fragment only.
- Risks/study notes: duplicates `BPF_ADD` cases in the macro expansion, likely intentionally harmless redundancy.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_or.c`
- Purpose: `BPF_ATOMIC_OR` semantic tests mirroring the `atomic_and` structure.
- Important symbols/config: covers non-fetch source preservation, fetch-old-value semantics, 32-bit zero-extension, and `R0` preservation to catch JIT clobbering.
- Dependencies/integration: verifier harness fragment.
- Risks/study notes: useful pair with `atomic_and.c` to see consistent atomic-op contract across operators.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_xchg.c`
- Purpose: smoke tests for atomic exchange (`BPF_XCHG`) in 64-bit and 32-bit widths.
- Important symbols/config: each case stores a stack value, exchanges with immediate `4`, then checks returned old value and final stored value.
- Dependencies/integration: simple harness fragment.
- Risks/study notes: minimal semantic baseline for exchange before more complex fetch/cmpxchg cases.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_xor.c`
- Purpose: `BPF_ATOMIC_XOR` coverage with and without fetch, including 32-bit mode.
- Important symbols/config: same structure as `atomic_or`/`atomic_and`, with explicit checks for value `0x101` and source-register/R0 preservation.
- Dependencies/integration: verifier harness fragment.
- Risks/study notes: comments explicitly tie one check to fear of x86 JIT clobbering.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/basic.c`
- Purpose: minimal verifier sanity cases for empty programs and missing/invalid exits.
- Important symbols/config: cases `"empty prog"`, `"only exit insn"`, `"no bpf_exit"` with expected verifier error strings.
- Dependencies/integration: foundational harness fragment.
- Risks/study notes: shows that even a lone `EXIT` is rejected if `R0` was never initialized.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_call.c`
- Purpose: basic validation of helper-call instruction encoding and argument initialization.
- Important symbols/config: raw `BPF_CALL` opcode misuse cases, invalid helper ID case, and two `get_cgroup_classid` cases showing bad vs preserved `R1` context register usage.
- Dependencies/integration: uses `.prog_type = BPF_PROG_TYPE_SCHED_CLS` for helper availability context.
- Risks/study notes: good starter file for raw instruction encoding constraints: source mode, reserved fields, and helper existence are all checked separately.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_instr.c`
- Purpose: mixed arithmetic/ALU verifier/JIT sanity tests.
- Important symbols/config: covers add/sub/mul, zero-extension from 32-bit xor, 32/64-bit arithmetic right shifts on immediates and registers, zero-shift edge cases, invalid 64-bit `BPF_END`, and `MOV64` self-copy/copy bounds behavior.
- Dependencies/integration: harness fragment using `.retval` and program-type overrides where range checking matters.
- Risks/study notes: useful for understanding verifier-visible zero-extension and sign behavior after ALU32 ops.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_stx_ldx.c`
- Purpose: negative tests for invalid register numbers in `STX`, `ST`, and `LDX`.
- Important symbols/config: explicit malformed encodings expecting errors like `"R15 is invalid"` and `"R11 is invalid"`.
- Dependencies/integration: harness fragment.
- Risks/study notes: purely instruction-decoding validation.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/bpf_loop_inline.c`
- Purpose: tests verifier/JIT inlining of `bpf_loop()` callbacks into pseudo-calls, including BTF-described subprograms and stack-slot placement.
- Important symbols/config: `BTF_TYPES` defines minimal raw BTF for `main` and callback functions; `PSEUDO_CALL_INSN()` and `HELPER_CALL_INSN()` describe expected rewritten instructions. Cases cover when loop calls should inline, should remain helper calls, dead callback functions, stack-slot layout for loop variables, and a big-program filler path.
- Dependencies/integration: heavily coupled to the verifier/JIT rewrite pipeline and harness features like `.expected_insns`, `.unexpected_insns`, `.func_info`, and `.fill_helper`.
- Risks: these are brittle structural tests, sensitive to instruction rewriting details, func-info indices, and stack-layout policy. Comments reveal why direct macros like `BPF_CALL_REL` are avoided here.
- Study notes: this is one of the richer files for understanding how selftests assert not just accept/reject, but exact rewritten instruction shapes.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/bpf_st_mem.c`
- Purpose: verifier tests for immediate stores to stack via `BPF_ST_MEM`, especially zero-marking, range tracking, and sign tracking.
- Important symbols/config: cases prove that stored immediates can later constrain return-value range, including variable-offset zero writes and signed comparisons after reloading `-44`.
- Dependencies/integration: harness uses program types with constrained return ranges to make verifier precision observable.
- Risks/study notes: comments document a subtle verifier distinction between immediate zero stores and stack-zero liveness/marking behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/calls.c`
- Purpose: very broad verifier coverage for subprogram calls, kfunc calls, stack-depth accounting, pointer/refcount rules across frames, map-value passing, packet-pointer provenance, and pruning correctness.
- Important symbols/config: mixes raw subprog calls (`src_reg=1`), pseudo-kfunc calls (`BPF_PSEUDO_KFUNC_CALL`), map fixups, acquire/release style kfunc tests, cross-frame stack passing, call-depth overflow, recursive-call detection, and liveness/pruning edge cases. Many cases use harness fields like `.fixup_kfunc_btf_id`, `.fixup_map_hash_*`, `.flags`, and program-type overrides.
- Dependencies/integration: deeply tied to verifier internals and harness machinery; not standalone code. Also depends on visible kernel structs like `__sk_buff` and helper IDs.
- Risks: dense file with many overlapping verifier concepts; error strings often reflect the first failing rule rather than the “logical” one. It is easy to misread pointer/null-state and caller/callee stack ownership transitions without tracing each register.
- Study notes: this is the main corpus for verifier interprocedural reasoning. Study by theme: kfunc typing, subprog control flow, stack depth, then pointer/map-value propagation.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/ctx_sk_lookup.c`
- Purpose: context-access matrix for `struct bpf_sk_lookup`.
- Important symbols/config: first case exhaustively validates legal 1/2/4-byte reads across scalar fields, 1/2/4-byte chunking of IPv6 arrays, and 8-byte read of `sk`; later cases reject illegal widths, out-of-bounds reads, unaligned accesses, and all writes.
- Dependencies/integration: requires `.prog_type = BPF_PROG_TYPE_SK_LOOKUP` and `.expected_attach_type = BPF_SK_LOOKUP`.
- Risks/study notes: this file is effectively a whitelist/blacklist specification for verifier context access rules on SK_LOOKUP programs.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/ctx_skb.c`
- Purpose: large access-control test matrix for `struct __sk_buff` across multiple program types.
- Important symbols/config: covers readable/writable skb fields, socket-vs-tc-vs-sk_skb differences, direct packet read/write patterns, `cb[]` access granularity/alignment, special fields like `gso_segs`, `gso_size`, `hwtstamp`, `wire_len`, and pointer-comparison misuse cases.
- Dependencies/integration: depends on `offsetof(struct __sk_buff, ...)`, many program-type overrides, alignment flags, and packet-pointer semantics in SK_SKB/SCHED_CLS/CGROUP_SKB/etc.
- Risks: context accessibility is program-type dependent, so identical instructions can flip between ACCEPT/REJECT. Endianness-conditioned byte/halfword tests around `hash` are especially ABI-sensitive.
- Study notes: best read as a permission table for skb context fields plus packet-pointer proof patterns.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/dead_code.c`
- Purpose: verifier dead-code elimination and reachability tests, including dead code around subprograms.
- Important symbols/config: cases place unreachable blocks at start/middle/end, inside/around called functions, and verify zero-extension/liveness remains correct through dead branches.
- Dependencies/integration: harness fragment with some unprivileged-mode call restrictions.
- Risks/study notes: useful for understanding that verifier acceptance is based on reachable code paths, but subprog boundaries still matter for structural validation.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/direct_value_access.c`
- Purpose: verifier tests for direct map-value pointer loads via `BPF_PSEUDO_MAP_VALUE`.
- Important symbols/config: positive/negative cases vary pseudo-offsets, access sizes, alignment, small vs 48-byte maps, and raw malformed `LD_IMM64` encodings. Several cases show legal “one-past-base then negative offset” patterns and invalid out-of-range pseudo offsets.
- Dependencies/integration: relies on harness map fixups like `.fixup_map_array_48b` and `.fixup_map_array_small`.
- Risks: direct value access rules are subtle: legality depends on pseudo-offset plus actual access offset/size, not just final effective address intuition. Raw pseudo encoding tests also validate loader-side instruction form rules.
- Study notes: strong reference for map-value direct addressing semantics and verifier diagnostics.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/event_output.c`
- Purpose: reusable instruction template testing `bpf_perf_event_output()` availability across program types.
- Important symbols/config: macro `__PERF_EVENT_INSNS__` builds a stack struct payload and helper call; repeated cases vary only `.prog_type` and sometimes `.expected_attach_type`.
- Dependencies/integration: harness supplies `.fixup_map_event_output` for the perf-event array map FD.
- Risks/study notes: this is more about helper allowlists and calling convention than payload logic.

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/jit.c`
- Purpose: JIT-oriented semantic regression tests for ALU operations and branch layout.
- Important symbols/config: cases check shift ops by immediate/register, `ldimm64` lowering behavior, many mul/div/mod combinations in 32/64-bit modes, signed jumps (`JSGT`/`JSLT`), and “torturous jumps” via external fill helpers.
- Dependencies/integration: harness fragment; some cases depend on external filler `bpf_fill_torturous_jumps`.
- Risks: many assertions target backend codegen quirks rather than verifier logic, so failures may be arch/JIT-specific. The torturous-jump cases intentionally stress branch relaxation and padding behavior.
- Study notes: good file for distinguishing verifier acceptance from runtime/JIT correctness checks.
