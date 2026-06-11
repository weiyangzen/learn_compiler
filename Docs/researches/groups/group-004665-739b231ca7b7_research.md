## `sources/bpf-next/tools/testing/selftests/rseq/param_test.c`
- Purpose: main rseq stress/selftest binary. It exercises per-CPU/per-mm-cid primitives through higher-level workloads: sharded spinlock, per-CPU increment, lockless list, buffer, memcpy buffer, and membarrier-assisted pointer swapping.
- Important symbols/config: global CLI options (`opt_test`, `opt_threads`, `opt_reps`, `opt_disable_rseq`, `opt_disable_mod`, `opt_mo`, `opt_rseq_legacy`), TLS counters (`signals_delivered`, `nr_abort`), and architecture-specific `RSEQ_INJECT_*` macros used to inject delay/yield/signal windows into critical sections.
- Dependencies/integration: includes `rseq.h`; all concurrency primitives are thin wrappers over exported rseq helpers such as `rseq_cmpeqv_storev`, `rseq_addv`, `rseq_cmpnev_storeoffp_load`, `rseq_cmpeqv_trystorev_storev`, `rseq_cmpeqv_trymemcpy_storev`, and optionally `rseq_offset_deref_addv`. `BUILDOPT_RSEQ_PERCPU_MM_CID` switches indexing from `cpu_id` to `mm_cid`.
- Risks: relies on `CPU_SETSIZE` fixed arrays and affinity stability; some tests abort on transient setup/resource failures rather than reporting; membarrier test assumes architecture support and can skip or abort depending on kernel behavior; signal/yield/sleep injection intentionally perturbs forward progress.
- Study notes: good entry point for understanding how the raw rseq primitives compose into data-structure operations. The `this_cpu_*` helpers show the expected retry loop pattern: sample CPU/cid, attempt rseq operation, retry on abort, treat positive return as compare failure.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-abi.h`
- Purpose: canonical userspace ABI definition for the `rseq` syscall and TLS structure layout.
- Important symbols: `enum rseq_abi_cpu_id_state`, `enum rseq_abi_flags`, `enum rseq_abi_cs_flags`, `struct rseq_abi_cs`, `struct rseq_abi_slice_ctrl`, and `struct rseq_abi`.
- Dependencies/integration: included by `rseq.h`; all architecture headers and `rseq.c` depend on exact field order/alignment. `cpu_id`, `rseq_cs`, `node_id`, `mm_cid`, and `slice_ctrl` are the fields directly consumed by inline asm and slice tests.
- Risks: layout is ABI-sensitive. Any field reordering/alignment change would break hard-coded offsets in arch backends such as x86. Flexible feature growth is intentional; callers must gate access using `rseq_size`.
- Study notes: the comments are valuable: they define thread ownership, atomicity expectations, restart semantics, and why `rseq_cs` must be cleared before unloading generated code or reclaiming descriptor memory.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-arm-bits.h`
- Purpose: ARM32 implementation of the templated rseq primitive bodies for compare/store, add, two-compare store, try-store+store, and try-memcpy+store.
- Important symbols: template-generated functions `rseq_*` via `RSEQ_TEMPLATE_IDENTIFIER(...)`; uses `RSEQ_ASM_DEFINE_TABLE`, `RSEQ_ASM_STORE_RSEQ_CS`, `RSEQ_ASM_CMP_CPU_ID`, and optional `RSEQ_COMPARE_TWICE`.
- Dependencies/integration: meant to be included multiple times from `rseq-arm.h` under different template macros (`CPU_ID`, `MM_CID`, relaxed/release). Depends on `rseq-bits-template.h` naming and `rseq_get_abi()`.
- Risks: heavy `asm goto`; correctness depends on exact register/clobber setup and restore paths, especially in `trymemcpy` which saves scratch state manually. `copylen <= 4kB` is documented but not enforced here.
- Study notes: this file is the architecture-specific realization of the generic API in `rseq.h`; compare it with other backends to see the invariant rseq protocol versus ISA-specific instruction sequences.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-arm.h`
- Purpose: ARM32 backend glue: defines signature encoding, memory barriers, section metadata emitters, abort stubs, and instantiates all ARM32 rseq templates.
- Important symbols/config: `RSEQ_SIG`, `rseq_smp_*`, `RSEQ_ASM_DEFINE_TABLE`, `RSEQ_ASM_DEFINE_EXIT_POINT`, `RSEQ_ASM_STORE_RSEQ_CS`, `RSEQ_ASM_CMP_CPU_ID`, `RSEQ_ASM_DEFINE_ABORT`.
- Dependencies/integration: included from `rseq.h` when `__ARMEL__` is set. Pulls in `rseq-arm-bits.h` four times for CPU-ID/MM-CID and relaxed/release variants plus CPU-ID-none relaxed helpers.
- Risks: big-endian handling is subtle; comments explain BE8/BE32 tradeoffs. Wrong signature encoding would break kernel abort recognition or debugger tooling.
- Study notes: this file captures the non-negotiable metadata contract with the kernel/debuggers: `__rseq_cs`, `__rseq_cs_ptr_array`, and `__rseq_exit_point_array`.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-arm64-bits.h`
- Purpose: AArch64 primitive implementations for the same rseq operations as other backends, using more factored helper macros than ARM32.
- Important symbols: template-generated inline functions; uses `RSEQ_ASM_OP_CMPEQ`, `RSEQ_ASM_OP_R_LOAD`, `RSEQ_ASM_OP_FINAL_STORE[_RELEASE]`, `RSEQ_ASM_OP_R_BAD_MEMCPY`.
- Dependencies/integration: included by `rseq-arm64.h` under multiple template combinations. Reads current CPU/cid from `rseq_get_abi()->...` through `Qo` memory constraints.
- Risks: relies on helper macros choosing correct temporary registers and on release variants using release-store primitives. `BAD_MEMCPY` is bytewise and intentionally not optimized.
- Study notes: cleaner than some other backends because most instruction idioms are centralized in `rseq-arm64.h`; useful as a reference for the abstract primitive flow.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-arm64.h`
- Purpose: AArch64 backend definitions for signature, barriers, load-acquire/store-release helpers, metadata emission, and macroized instruction building blocks.
- Important symbols: `RSEQ_SIG_CODE`, `RSEQ_SIG_DATA`, `RSEQ_ASM_TMP_REG*`, `RSEQ_ASM_OP_*` family, and repeated inclusion of `rseq-arm64-bits.h`.
- Dependencies/integration: selected by `rseq.h` for `__AARCH64EL__`. Supplies the macro vocabulary consumed by `rseq-arm64-bits.h`.
- Risks: endianness split between code and data is explicitly handled; missing that would make abort signatures wrong on big-endian AArch64. Barrier selection matters for release variants and standalone lock/unlock helpers.
- Study notes: the `RSEQ_ASM_OP_*` layer is the main architecture abstraction. It makes it easier to reason about protocol steps independently from exact encoding.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-bits-reset.h`
- Purpose: cleanup header to undefine template naming macros after each backend inclusion pass.
- Important symbols: undefines `RSEQ_TEMPLATE_IDENTIFIER`, `RSEQ_TEMPLATE_CPU_ID_FIELD`, `RSEQ_TEMPLATE_CPU_ID_OFFSET`, `RSEQ_TEMPLATE_SUFFIX`.
- Dependencies/integration: included at the end of every `rseq-*-bits.h` file to prevent template state leaking into subsequent inclusions.
- Risks: tiny but important; omission would cause silent macro collisions and wrong symbol generation.
- Study notes: confirms the architecture files are using a multi-include template pattern rather than a standalone compilation unit.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-bits-template.h`
- Purpose: maps template mode macros to a suffix and field/offset selection for generated function names.
- Important symbols: `RSEQ_TEMPLATE_CPU_ID_OFFSET`, `RSEQ_TEMPLATE_CPU_ID_FIELD`, `RSEQ_TEMPLATE_SUFFIX`, `RSEQ_TEMPLATE_IDENTIFIER(x)`.
- Dependencies/integration: first include in each `rseq-*-bits.h`; bridges generic API variants (`cpu_id`, `mm_cid`, or none; relaxed vs release) to concrete symbol names such as `rseq_addv_relaxed_cpu_id`.
- Risks: wrong suffix mapping would mis-dispatch the generic wrappers in `rseq.h`. Error branches intentionally block direct inclusion.
- Study notes: understanding this file makes the generated symbol matrix in `rseq.h` much easier to follow.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-generic-thread-pointer.h`
- Purpose: generic thread-pointer accessor using GCC builtin support.
- Important symbols: `rseq_thread_pointer()`.
- Dependencies/integration: fallback implementation included by `rseq-thread-pointer.h` for architectures without custom TP accessors.
- Risks: assumes compiler support for `__builtin_thread_pointer()`.
- Study notes: simple but central; `rseq.c` computes `rseq_offset` relative to this pointer.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-mips-bits.h`
- Purpose: MIPS implementation of templated rseq primitives, including relaxed/release variants and memcpy helpers.
- Important symbols: template-generated `rseq_*` functions; uses MIPS width macros like `LONG_L`, `LONG_S`, `LONG_ADDI`.
- Dependencies/integration: included by `rseq-mips.h`; depends on MIPS-specific section emitters, signature macros, and width selection.
- Risks: scratch register usage (`$4`) and explicit teardown in memcpy path are ABI-sensitive. Correctness differs between 32-bit and 64-bit through macros rather than separate source files.
- Study notes: good example of how the same logical primitive is adapted across variable word sizes and mixed endianness handling.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-mips.h`
- Purpose: MIPS backend glue: chooses `RSEQ_SIG`, barrier semantics, word-size helpers, section metadata, and template instantiations.
- Important symbols: `RSEQ_SIG`, `LONG*`/`U32_U64_PAD`, `RSEQ_ASM_DEFINE_*`, `RSEQ_ASM_CMP_CPU_ID`.
- Dependencies/integration: included from `rseq.h` for `__mips__`; drives `rseq-mips-bits.h`.
- Risks: nanoMIPS/microMIPS signature encoding is endian-sensitive; table/exit-point encoding differs between 32/64-bit and must match kernel expectations.
- Study notes: comments document why the signature differs across MIPS ISA encodings, which is easy to miss if only reading the asm bodies.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k-bits.h`
- Purpose: OpenRISC backend implementation of rseq primitives, including `rseq_offset_deref_addv`.
- Important symbols: template-generated compare/store/add/memcpy routines; `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV` is defined here.
- Dependencies/integration: included by `rseq-or1k.h`; depends on OR1K helper macros such as `RSEQ_ASM_OP_R_DEREF_ADDV`.
- Risks: fewer mainstream users means backend drift is possible; correctness relies on custom branch-delay-slot aware asm macros.
- Study notes: presence of `offset_deref_addv` matters because `param_test.c` gates the membarrier test on this capability.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k-thread-pointer.h`
- Purpose: OpenRISC-specific thread pointer accessor using register `r10`.
- Important symbols: `rseq_thread_pointer()`.
- Dependencies/integration: selected by `rseq-thread-pointer.h` when `__or1k__` is defined.
- Risks: hard-codes ABI knowledge for TLS register usage.
- Study notes: architecture-specific TP accessors are small but essential for `rseq_offset` math in `rseq.c`.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k.h`
- Purpose: OpenRISC backend glue with signature, barriers, metadata macros, instruction helpers, and template instantiation.
- Important symbols: `RSEQ_SIG`, `RSEQ_ASM_TMP_REG_*`, `RSEQ_ASM_OP_*`, especially `RSEQ_ASM_OP_R_BAD_MEMCPY` and `RSEQ_ASM_OP_R_DEREF_ADDV`.
- Dependencies/integration: included by `rseq.h`; consumed by `rseq-or1k-bits.h`.
- Risks: uses multiple reserved registers and explicit manual address construction; any assembler syntax drift would be costly to diagnose.
- Study notes: this header exposes the minimum backend contract needed by the common template bodies.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc-bits.h`
- Purpose: PowerPC implementation of rseq primitives, with relaxed/release variants and manual memcpy.
- Important symbols: template-generated functions and backend ops like `RSEQ_ASM_OP_R_MEMCPY`, `RSEQ_ASM_OP_R_LOADX`.
- Dependencies/integration: included by `rseq-ppc.h`; uses `r17` as a primary scratch register and optional compare-twice exit points.
- Risks: PowerPC memory-order distinctions (`sync` vs `lwsync`) are subtle; release variants rely on correct barrier selection. Hard-coded register usage increases ABI sensitivity.
- Study notes: worthwhile for studying how a backend integrates debugger metadata plus data-path operations while preserving rseq restart rules.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc-thread-pointer.h`
- Purpose: PowerPC-specific thread pointer accessor from ABI-defined register (`r13` on ppc64, `r2` on 32-bit).
- Important symbols: `rseq_thread_pointer()`.
- Dependencies/integration: chosen by `rseq-thread-pointer.h` under `__PPC__`.
- Risks: assumes SysV/ELF ABI register conventions.
- Study notes: matches the rest of the ppc backend’s explicit ABI awareness.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc.h`
- Purpose: PowerPC backend macro layer: signature, barriers, section emitters, load/store/cmp helpers, and template instantiation.
- Important symbols: `RSEQ_SIG`, `rseq_smp_lwsync`, `RSEQ_STORE_LONG`, `RSEQ_LOAD_LONG`, `RSEQ_ASM_DEFINE_ABORT`, `RSEQ_ASM_OP_*`.
- Dependencies/integration: included by `rseq.h`, feeds `rseq-ppc-bits.h`, and adapts behavior for PPC64 vs 32-bit.
- Risks: 32-bit comments note BE-only support for emitted metadata layout. Multiple relocation/address-construction paths must stay consistent with assembler/linker behavior.
- Study notes: the split between PPC64 and non-PPC64 definitions is important because the metadata format and pointer-size assumptions change materially.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-riscv-bits.h`
- Purpose: RISC-V implementation of templated rseq primitives, including `rseq_offset_deref_addv`.
- Important symbols: template-generated functions, `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV`, bytewise memcpy helper path.
- Dependencies/integration: included by `rseq-riscv.h`; uses helper macros for load/store, final store release, and dereference-add.
- Risks: assumes little-endian support only via the parent header; manual bytewise memcpy and explicit temp registers must remain restart-safe.
- Study notes: like OR1K, this backend exposes the offset-deref primitive required by the membarrier test.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-riscv.h`
- Purpose: RISC-V backend definitions for signature selection, fences, word-size helpers, metadata emission, and instruction helper macros.
- Important symbols: `RSEQ_SIG`, `REG_L`, `REG_S`, `RSEQ_ASM_TMP_REG_*`, `RSEQ_ASM_OP_*`, repeated inclusion of `rseq-riscv-bits.h`.
- Dependencies/integration: selected by `rseq.h` for `__riscv`; depends on `<asm/fence.h>` and endianness macros.
- Risks: explicitly rejects big-endian; signature uses an illegal CSR write rather than `ebreak`, so kernel-side expectations depend on this exact uncommon instruction.
- Study notes: the comments explain why the signature choice differs from other architectures: distinguishability and guaranteed trap behavior.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-s390-bits.h`
- Purpose: s390 implementation of rseq primitives for compare/store, add, two-compare store, try-store+store, and try-memcpy+store.
- Important symbols: template-generated functions using `LONG_*` macros and explicit teardown for memcpy scratch recovery.
- Dependencies/integration: included by `rseq-s390.h`; uses `r0`/`r1` scratch registers and parent macros for failure sections.
- Risks: s390 uses separate failure sections and `jg` branches in abort/cmpfail paths; correctness depends on assembler/linker handling and TSO assumptions for release variants.
- Study notes: compare/store paths are relatively direct; memcpy paths are more instructive because they show restart-safe restoration obligations.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-s390.h`
- Purpose: s390 backend glue: trap signature, barriers, metadata emission, comparison/store helpers, and template instantiation.
- Important symbols: `RSEQ_SIG`, `LONG_L/S/CMP/...`, `RSEQ_ASM_DEFINE_ABORT`, `RSEQ_ASM_DEFINE_CMPFAIL`.
- Dependencies/integration: included from `rseq.h`; provides the macro vocabulary consumed by `rseq-s390-bits.h`.
- Risks: uses `rseq_barrier()` in acquire/release helpers rather than stronger custom fences in some cases; that is intentional within s390’s model but easy to misread. Only 64-bit style long ops are defined here.
- Study notes: comment “s390 is TSO” in the bits file explains why release variants do not need extra fences.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-slice-hist.py`
- Purpose: offline trace analysis utility for rseq slice-extension activity from `trace-cmd` output.
- Important symbols: `load_kallsyms`, `pending`, `histograms`, `OnlineHarmonicMean`, and handlers `handle_start`, `handle_cancel`, `handle_expire`.
- Dependencies/integration: uses Python `tracecmd` bindings plus `/proc/kallsyms`; expects events `hrtimer_start`, `hrtimer_cancel`, and `hrtimer_expire_entry` in `trace.dat`.
- Risks: `handle_start` indexes `ksyms[...]` directly and can throw if a function address is missing; final print assumes every `comm` in `histograms` also has an `ohms[comm]`, which is false for purely expired buckets. Requires privileged symbol visibility on many systems.
- Study notes: useful companion to `slice_test.c`; it correlates timer lifetimes to slice behavior and treats expiration as a special `-1` bucket.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-thread-pointer.h`
- Purpose: architecture selector for thread-pointer access helper headers.
- Important symbols: conditional includes for x86, PPC, OR1K, else generic builtin version.
- Dependencies/integration: included by `rseq.h`; `rseq.c` and inline asm wrappers depend on `rseq_thread_pointer()`.
- Risks: architecture coverage is selective; unsupported arches fall back to builtin TP support.
- Study notes: small dispatch header, but it explains why only some arches need custom TP extraction.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-x86-bits.h`
- Purpose: x86/x86_64 implementation of templated rseq primitives, including `offset_deref_addv`.
- Important symbols: template-generated `rseq_*` helpers for both 64-bit and 32-bit subtargets; `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV` is defined under x86_64.
- Dependencies/integration: included by `rseq-x86.h`; directly uses thread-pointer-relative offsets (`RSEQ_CS_OFFSET`, `RSEQ_TEMPLATE_CPU_ID_OFFSET`) instead of `rseq_get_abi()` memory operands because of GCC/TLS asm issues.
- Risks: many paths depend on exact segment-relative addressing and compiler constraints. 32-bit release uses a locked dummy add as full barrier. The x86_64 offset-deref primitive performs an in-place add through a double indirection; this is exactly the primitive used by the membarrier test.
- Study notes: this backend is the most tightly coupled to `rseq_offset` and fixed ABI offsets; it is the clearest example of why `rseq-abi.h` layout stability matters.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-x86-thread-pointer.h`
- Purpose: x86 thread-pointer accessor using GCC builtin on new compilers, else explicit `%fs:0`/`%gs:0`.
- Important symbols: `rseq_thread_pointer()`, guarded by `__GNUC_PREREQ(11, 1)`.
- Dependencies/integration: selected by `rseq-thread-pointer.h` for x86 targets.
- Risks: older compiler fallback is segment-register specific and assumes standard TLS setup.
- Study notes: the fallback path explains how the rest of the x86 backend can use TP-relative offsets without libc help.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-x86.h`
- Purpose: x86 backend macro layer with signature, hard-coded ABI offsets, memory barriers, metadata section emitters, and template instantiation.
- Important symbols/config: `RSEQ_SIG`, `RSEQ_CPU_ID_OFFSET`, `RSEQ_CS_OFFSET`, `RSEQ_MM_CID_OFFSET`, `RSEQ_ASM_TP_SEGMENT`, `RSEQ_ASM_DEFINE_ABORT`, repeated inclusion of `rseq-x86-bits.h`.
- Dependencies/integration: included from `rseq.h`; provides all x86-specific helper macros to the bits file. Hard-coded offsets correspond to fields in `struct rseq_abi`.
- Risks: the comment notes a GCC-8 asm/TLS optimization bug driving design choices. Any divergence between hard-coded offsets and `struct rseq_abi` layout is catastrophic. 32-bit and 64-bit have separate metadata encodings and fence semantics.
- Study notes: this is the backend most obviously optimized for real-world compiler quirks and glibc TLS layout.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq.c`
- Purpose: runtime support library for userspace rseq registration, libc coexistence, TLS storage, feature-size negotiation, and fallback CPU/node queries.
- Important symbols/config: weak libc symbols `__rseq_offset/__rseq_size/__rseq_flags`, globals `rseq_offset`, `rseq_size`, `rseq_flags`, `rseq_ownership`, TLS storage `__thread union rseq_tls __rseq`, constructor `rseq_init`, destructor `rseq_exit`, and registration helpers `__rseq_register_current_thread`, `rseq_unregister_current_thread`, `rseq_available`.
- Dependencies/integration: central implementation behind `rseq.h`. Uses `getauxval(AT_RSEQ_ALIGN/AT_RSEQ_FEATURE_SIZE)` to reconcile kernel feature size with glibc-exposed size. `rseq_init` decides whether libc owns registration or this library manages it directly.
- Risks: constructor-time symbol probing via `dlsym(RTLD_NEXT, ...)` is subtle; mixed libc/kernel feature sizes are normalized with special cases for historical 20-byte vs 32-byte behavior. Registration failure after one successful thread is treated as fatal process incoherence.
- Study notes: this file explains the library’s compatibility model. Key idea: `rseq_size` is feature size, `rseq_alloc_size` is allocated/registered area, and `rseq_offset` is always TP-relative even when libc owns registration.

## `sources/bpf-next/tools/testing/selftests/rseq/rseq.h`
- Purpose: public userspace rseq API: ABI accessors, capability checks, generic wrappers that dispatch to architecture-specific inline asm implementations, and utility barriers/macros.
- Important symbols: `rseq_get_abi`, `rseq_current_cpu_raw`, `rseq_cpu_start`, `rseq_current_cpu`, `rseq_node_id_available`, `rseq_mm_cid_available`, `rseq_prepare_unload`, enums `rseq_mo` and `rseq_percpu_mode`, and generic wrappers like `rseq_addv`, `rseq_cmpeqv_storev`, `rseq_cmpeqv_trymemcpy_storev`.
- Dependencies/integration: includes `rseq-abi.h`, `compiler.h`, `rseq-thread-pointer.h`, then one architecture backend header. `param_test.c`, `slice_test.c`, and `syscall_errors_test.c` all consume this API.
- Risks: dispatch wrappers return `-1` for unsupported memory-order or mode combinations, so callers must choose valid combinations. Availability of fields like `node_id`/`mm_cid` depends on `rseq_size`, not just struct definition.
- Study notes: best top-level header for understanding intended usage: read current CPU/cid, enter an arch-specific critical section, and fall back when registration or field support is absent.

## `sources/bpf-next/tools/testing/selftests/rseq/run_legacy_check.sh`
- Purpose: shell wrapper to run `legacy_check` with glibc’s automatic rseq registration disabled.
- Important config: sets `GLIBC_TUNABLES="${GLIBC_TUNABLES:-}:glibc.pthread.rseq=0"`.
- Dependencies/integration: relies on a `legacy_check` binary elsewhere in the selftests build; complements `rseq.c`’s libc/no-libc ownership logic.
- Risks: assumes glibc tunables are honored and shell environment concatenation is acceptable.
- Study notes: the wrapper highlights that many tests need to force “library-managed” rather than “glibc-managed” registration paths.

## `sources/bpf-next/tools/testing/selftests/rseq/run_param_test.sh`
- Purpose: orchestration script for the large `param_test` matrix, including default runs, delay injection runs, legacy mode, optimized mode, compare-twice builds, and mm_cid builds.
- Important symbols/config: `TEST_LIST`, `TEST_NAME`, `REPS`, `SLOW_REPS` (declared but unused here), `NR_THREADS=6*NR_CPUS`, `do_tests()`, `inject_blocking()`, and `GLIBC_TUNABLES` export.
- Dependencies/integration: invokes `param_test`, `param_test_compare_twice`, `param_test_mm_cid`, `param_test_mm_cid_compare_twice`, and `check_optimized`.
- Risks: heavy runtime cost on large CPU-count systems; assumes binaries exist in cwd; `SLOW_REPS` being unused suggests stale tuning; uses backtick command substitution and shell arrays, so portability is bash-specific.
- Study notes: this script is the clearest manifest of intended coverage across primitive types, instrumentation modes, and libc registration modes.

## `sources/bpf-next/tools/testing/selftests/rseq/run_syscall_errors_test.sh`
- Purpose: wrapper for `syscall_errors_test` with glibc rseq registration disabled.
- Important config: same `GLIBC_TUNABLES` override pattern as other wrappers.
- Dependencies/integration: ensures syscall error testing starts from an unregistered current thread.
- Risks: minimal; same tunable assumption as other scripts.
- Study notes: pairs with `syscall_errors_test.c` to validate raw syscall errno behavior without libc interference.

## `sources/bpf-next/tools/testing/selftests/rseq/run_timeslice_test.sh`
- Purpose: wrapper to run `slice_test` only when optimized rseq mode is supported, again with glibc registration disabled.
- Important config: exports `GLIBC_TUNABLES`, checks `./check_optimized`, then runs `./slice_test`.
- Dependencies/integration: supports the time-slice-extension test flow; expected to be used with kernels exposing the new prctl/syscall behavior.
- Risks: silent skip on unsupported optimized mode may hide missing kernel coverage if not watched.
- Study notes: unlike most other tests, this one is explicitly tied to optimized mode support.

## `sources/bpf-next/tools/testing/selftests/rseq/slice_test.c`
- Purpose: kselftest-harness test for the rseq time-slice extension facility, measuring request/grant/yield behavior under controlled scheduler noise.
- Important symbols/config: `PR_RSEQ_SLICE_EXTENSION*`, `__NR_rseq_slice_yield`, `struct noise_params`, fixture `slice_ext`, variants controlling total/slice/noise/sleep durations, `noise_thread`, and the main `TEST_F(slice_ext, slice_test)` counters (`success`, `yielded`, `scheduled`, `raced`, `aborted`).
- Dependencies/integration: uses `rseq.h`, `../kselftest_harness.h`, `prctl()` control plane, and direct access to `struct rseq_abi.slice_ctrl`. Setup registers rseq and pins the process to one CPU before starting an interfering thread.
- Risks: depends on experimental/new kernel interfaces; numeric syscall/prctl fallbacks are hard-coded. The test prints stats but does not assert specific thresholds, so it is more observational than pass/fail semantic validation once setup succeeds.
- Study notes: useful for understanding the new `slice_ctrl` ABI fields. `no_yield` variant deliberately forces a syscall after grant to study abort behavior.

## `sources/bpf-next/tools/testing/selftests/rseq/syscall_errors_test.c`
- Purpose: direct negative/positive testing of the raw `rseq` syscall’s errno contracts.
- Important symbols: local `sys_rseq()`, `global_rseq = rseq_get_abi()`, and explicit checks for `EINVAL`, `EFAULT`, `EBUSY`, `EPERM`.
- Dependencies/integration: uses `rseq.h` for `rseq_available()`, `rseq_get_abi()`, ABI flags, and `RSEQ_SIG`. Intended to run with glibc auto-registration disabled via wrapper.
- Risks: `EFAULT` case is guarded to avoid unreliable address-space behavior on 32-bit userspace / some alternate-address-space architectures. Uses `strerrorname_np`, so libc support matters.
- Study notes: compact but valuable for syscall contract coverage; shows registration/unregistration lifecycle independently of the higher-level helper library.

## `sources/bpf-next/tools/testing/selftests/rtc/Makefile`
- Purpose: build definition for the RTC selftest target `rtctest`.
- Important config: `CFLAGS += -O3 -Wl,-no-as-needed -Wall -I$(top_srcdir)/usr/include`, `LDLIBS += -lrt -lpthread -lm`, `TEST_GEN_PROGS = rtctest`, `TEST_FILES := settings`.
- Dependencies/integration: includes `../lib.mk`, so it fits the kselftest build harness conventions.
- Risks: `-Wl,-no-as-needed` in `CFLAGS` is linker-specific and relies on the surrounding build system passing flags through compatibly.
- Study notes: unrelated to rseq logic, but it shows the broader selftests tree uses small per-directory make fragments plus shared infrastructure.
