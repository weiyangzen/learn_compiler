## `sources/bpf-next/arch/mips/math-emu/dsemul.c`
- Purpose: delay-slot emulation by copying one user instruction plus a synthetic `BREAK_MATH()` trap into a per-process user page at `STACK_TOP`, then jumping user EPC there instead of fully interpreting arbitrary MIPS instructions.
- Important symbols: `struct emuframe`, `dsemul_page()`, `alloc_emuframe()`, `free_emuframe()`, `mips_dsemul()`, `dsemul_thread_cleanup()`, `dsemul_thread_rollback()`, `do_dsemulret()`. Per-mm state lives in `mm->context.bd_emupage_*`; per-thread state lives in `thread.bd_emu_*`.
- Dependencies/integration: relies on `access_process_vm()` to write user memory, MIPS ISA16/microMIPS helpers, `BREAK_MATH`, and FPU emulator stats via `MIPS_FPU_EMU_INC_STATS`. Cleanup hooks are split across thread, mm, and trap-return paths.
- Risks: user-controlled execution inside the emulation page means cleanup must tolerate fake `BRK_MEMU`, branches into the page, signals, and instruction-generated traps. Allocation waits on a shared bitmap and signal interruption returns `SIGBUS`. `within_emuframe()` trusts EPC range only, so correctness depends on matching thread frame bookkeeping.
- Study notes: this file is mostly lifecycle/state-management glue, not arithmetic emulation.

## `sources/bpf-next/arch/mips/math-emu/ieee754.c`
- Purpose: defines the canonical single-precision and double-precision special-value tables used throughout the software FPU.
- Important symbols: `__ieee754dp_spcvals[]`, `__ieee754sp_spcvals[]`, initializer macros `xPCNST`, `DPCNST`, `SPCNST`.
- Dependencies/integration: layout must match `union ieee754dp`/`union ieee754sp` bitfields from `ieee754.h`; indices are consumed via macros like `ieee754sp_zero()`, `ieee754dp_inf()`.
- Risks: all special-case helpers depend on array ordering staying consistent with the `IEEE754_SPCVAL_*` constants in `ieee754.h`.
- Study notes: this file contains data only; policy comes from the header macros and CSR mode bits.

## `sources/bpf-next/arch/mips/math-emu/ieee754.h`
- Purpose: public interface and core type definitions for the MIPS software IEEE754 emulator.
- Important symbols: `union ieee754dp`, `union ieee754sp`, exception/class constants, compare-op constants, `_ieee754_csr`, `ieee754_csr` accessor onto `current->thread.fpu.fcr31`, and the large set of SP/DP function prototypes.
- Dependencies/integration: depends on kernel task state and MIPS bitfield layout macros; special-value accessors bind to the arrays from `ieee754.c`.
- Risks: direct overlay of `fcr31` via `ieee754_csr` makes emulator correctness sensitive to exact CSR bit layout and current-thread context. NaN and ABS/NEG behavior is mode-dependent via `nan2008` and `abs2008`.
- Study notes: this header is the semantic center of the emulator; most `.c` files are narrow operators built around these unions, macros, and CSR flags.

## `sources/bpf-next/arch/mips/math-emu/ieee754d.c`
- Purpose: debug dump helpers for SP/DP values.
- Important symbols: `ieee754dp_dump()`, `ieee754sp_dump()`.
- Dependencies/integration: uses `ieee754{sp,dp}_class()` plus mantissa/exponent macros from the SP/DP headers; prints with `printk()`.
- Risks: verbose kernel logging, intended for diagnostics only. No exception handling or state mutation beyond printing.
- Study notes: useful for understanding how the code classifies NaN/Inf/denormal/normal encodings.

## `sources/bpf-next/arch/mips/math-emu/ieee754dp.c`
- Purpose: common double-precision helpers for classification, signaling-NaN quieting, rounding, and final result formatting.
- Important symbols: `ieee754dp_class()`, `ieee754dp_nanxcpt()`, `ieee754dp_format()`, private `ieee754dp_get_rounding()`.
- Dependencies/integration: built on `EXPLODEXDP`, `builddp()`, CSR rounding/denormal flags, and exception setters from `ieee754int.h`.
- Risks: `assert` is compiled out in headers, so invariants are documentary only. `ieee754dp_format()` is central: underflow/overflow, gradual denormals, inexact, and `nod` flushing all converge here.
- Study notes: most DP arithmetic operators likely normalize an intermediate and delegate final packing to `ieee754dp_format()`.

## `sources/bpf-next/arch/mips/math-emu/ieee754dp.h`
- Purpose: internal DP constants/macros and DP constructors.
- Important symbols: `DP_EBIAS`, `DP_EMIN`, `DP_EMAX`, `DP_FBITS`, `DP_HIDDEN_BIT`, `XDPSRS`, `DPDNORMx`, `builddp()`.
- Dependencies/integration: includes `ieee754int.h`; macros are consumed by DP math and debug code.
- Risks: `assert(expr)` is a no-op, so mis-normalized intermediates are unchecked at runtime. Sticky-shift macros are critical and easy to misuse.
- Study notes: this is the low-level encoding contract for all DP routines.

## `sources/bpf-next/arch/mips/math-emu/ieee754int.h`
- Purpose: shared internal helpers/macros for SP and DP paths.
- Important symbols: `ieee754_clearcx()`, `ieee754_setcx()`, `ieee754_setandtestcx()`, `ieee754_class_nan()`, `COMP*` temp-variable macros, `EXPLODE*` classification macros, `FLUSH*` denormal-to-zero macros.
- Dependencies/integration: all arithmetic files depend on these macros to unpack operands and manage CSR exception state.
- Risks: heavy macro use hides control flow and mutates multiple locals implicitly; denormal flushing depends on `ieee754_csr.nod`.
- Study notes: `EXPLODE*` plus `CLPAIR()` is the dominant dispatch pattern across operators.

## `sources/bpf-next/arch/mips/math-emu/ieee754sp.c`
- Purpose: SP equivalent of `ieee754dp.c`: classification, sNaN handling, rounding, and packing.
- Important symbols: `ieee754sp_class()`, `ieee754sp_nanxcpt()`, `ieee754sp_format()`, private `ieee754sp_get_rounding()`.
- Dependencies/integration: uses `SP_*` constants/macros, CSR state, and shared exception helpers.
- Risks: all SP operators rely on `ieee754sp_format()` for correct edge behavior; mistakes here would be global. `nod` mode can turn tiny results into signed zero/min normal depending on rounding mode.
- Study notes: compare directly with DP version; logic is structurally parallel.

## `sources/bpf-next/arch/mips/math-emu/ieee754sp.h`
- Purpose: internal SP constants/macros and SP constructor.
- Important symbols: `SP_EBIAS`, `SP_EMIN`, `SP_EMAX`, `SP_HIDDEN_BIT`, `XSPSRS`, `XSPSRS64`, `SPDNORMx`, `buildsp()`.
- Dependencies/integration: included by all SP arithmetic/convert/classify files.
- Risks: shift macros encode sticky semantics and are foundational for correctness. `assert` is disabled here too.
- Study notes: `XSPSRS64` is especially relevant for fused multiply-add where intermediates widen to 64 bits.

## `sources/bpf-next/arch/mips/math-emu/me-debugfs.c`
- Purpose: exposes per-CPU FPU emulator counters through debugfs and provides a local-CPU clear interface.
- Important symbols: `DEFINE_PER_CPU(fpuemustats)`, `fpuemu_stat_get()`, `adjust_instruction_counter_name()`, `fpuemustats_clear_show()`, `debugfs_fpuemu()`.
- Dependencies/integration: depends on `struct mips_fpu_emulator_stats` layout from `<asm/fpu_emulator.h>`; uses field offsets as opaque `void *` file-private data.
- Risks: `fpuemustats_clear_show()` clears only the current CPU’s counters, while reads sum online CPUs, so “clear” is not global. Large duplicated field lists are maintenance-heavy and must track struct changes exactly.
- Study notes: instruction debugfs names intentionally translate `_` to `.` to resemble real MIPS mnemonics.

## `sources/bpf-next/arch/mips/math-emu/sp_2008class.c`
- Purpose: implements IEEE 754-2008 `CLASS.f` for single precision, returning a 10-bit class bitmap.
- Important symbols: `ieee754sp_2008class()`.
- Dependencies/integration: uses `EXPLODEXSP` classification and `pr_err()` for unexpected classes.
- Risks: return encoding is positional and caller-dependent; any class enum drift would silently break results. Unknown class paths only log and return `0`.
- Study notes: sign selects whether the negative-class or positive-class half of the bitmap is shifted in.

## `sources/bpf-next/arch/mips/math-emu/sp_add.c`
- Purpose: single-precision addition with full class dispatch, denormal normalization, alignment, sign-aware add/subtract, and final rounding/packing.
- Important symbols: `ieee754sp_add()`.
- Dependencies/integration: relies on `CLPAIR()`, `SPDNORM*`, `XSPSRS()`, `ieee754sp_nanxcpt()`, `ieee754sp_zero()`, `ieee754sp_format()`.
- Risks: zero-sign results depend on rounding mode; NaN precedence is hand-enumerated. Alignment and normalization logic is macro-heavy and sensitive to off-by-one shifts.
- Study notes: structure is representative of classic software-FPU operators.

## `sources/bpf-next/arch/mips/math-emu/sp_cmp.c`
- Purpose: IEEE754 comparison helper with configurable unordered/less/equal/greater masks and signaling-NaN behavior.
- Important symbols: `ieee754sp_cmp()`.
- Dependencies/integration: consumes compare flags `IEEE754_CLT/CEQ/CGT/CUN`; clears exception state even for comparisons.
- Risks: compares by reinterpreting `x.bits`/`y.bits` through signed `int` temporaries and custom sign remapping, which is compact but subtle. Any assumption mismatch about `union ieee754sp.bits` signedness or endianness would be fragile.
- Study notes: NaNs short-circuit before numeric ordering.

## `sources/bpf-next/arch/mips/math-emu/sp_div.c`
- Purpose: single-precision division via manual restoring division on normalized mantissas.
- Important symbols: `ieee754sp_div()`.
- Dependencies/integration: full class-case table, `SPDNORM*`, then bit-by-bit quotient accumulation into `rm`, finalized via `ieee754sp_format()`.
- Risks: division loop is simple but slow; correctness depends on sticky remainder propagation. Zero/Inf invalid and divide-by-zero exceptions are explicitly raised.
- Study notes: `rm` is normalized after the quotient loop rather than during it.

## `sources/bpf-next/arch/mips/math-emu/sp_fdp.c`
- Purpose: converts double precision to single precision.
- Important symbols: `ieee754sp_fdp()`, helper `ieee754sp_nan_fdp()`.
- Dependencies/integration: pulls in both SP and DP headers, uses DP classification/NaN quieting, then truncates/rounds mantissa into SP space through `ieee754sp_format()`.
- Risks: denormal DP inputs are declared unrepresentable in SP and forced to underflow/inexact. Legacy NaN mode performs an extra sanity reclassification step and may substitute `ieee754sp_indef()`.
- Study notes: widening conversions likely live in the mirror DP file subset not shown here.

## `sources/bpf-next/arch/mips/math-emu/sp_fint.c`
- Purpose: converts 32-bit signed integer to single precision.
- Important symbols: `ieee754sp_fint()`.
- Dependencies/integration: fast-paths `0`, `±1`, `±10` using prebuilt constants; general path normalizes integer magnitude and delegates rounding/packing to `ieee754sp_format()`.
- Risks: special handling for `INT_MIN` avoids overflow on negation. Uses gradual right-shift with sticky behavior when magnitude exceeds representable mantissa width.
- Study notes: exponent starts at `SP_FBITS + 3` because intermediates are kept in GRS-extended format.

## `sources/bpf-next/arch/mips/math-emu/sp_flong.c`
- Purpose: converts 64-bit signed integer to single precision.
- Important symbols: `ieee754sp_flong()`.
- Dependencies/integration: same algorithmic shape as `sp_fint.c`, but with `u64 xm`.
- Risks: note the `1ULL << 63` special case for `S64_MIN`. Large integers lose precision through repeated sticky right shifts before final formatting.
- Study notes: this is also reused indirectly by `sp_rint.c`.

## `sources/bpf-next/arch/mips/math-emu/sp_fmax.c`
- Purpose: implements IEEE754-2008 `MAX` and `MAXA` for single precision.
- Important symbols: `ieee754sp_fmax()`, `ieee754sp_fmaxa()`.
- Dependencies/integration: uses class dispatch, sNaN quieting, and explicit sign/exponent/mantissa comparisons.
- Risks: tie-breaking rules are encoded manually and differ between `maxNum` and `maxNumMag`. Quiet-NaN policy prefers numbers over NaNs, except dual-qNaN returns left operand.
- Study notes: absolute-value variant compares exponent/mantissa without sign until final tie break.

## `sources/bpf-next/arch/mips/math-emu/sp_fmin.c`
- Purpose: implements IEEE754-2008 `MIN` and `MINA` for single precision.
- Important symbols: `ieee754sp_fmin()`, `ieee754sp_fmina()`.
- Dependencies/integration: mirrors `sp_fmax.c` structure with opposite ordering/tie rules.
- Risks: zero-sign tie behavior is deliberate: `fmin` returns `-0` when either zero is negative, while `fmina` also uses explicit sign-based ties.
- Study notes: compare with `sp_fmax.c` to understand policy differences rather than arithmetic differences.

## `sources/bpf-next/arch/mips/math-emu/sp_maddf.c`
- Purpose: fused multiply-add family for SP: `MADDF`, `MSUBF`, `MADD`, `MSUB`, `NMADD`, `NMSUB`.
- Important symbols: private `_sp_maddf()`, flag enum use `MADDF_NEGATE_PRODUCT`, `MADDF_NEGATE_ADDITION`, public wrappers.
- Dependencies/integration: widens product/addend mantissas into 64-bit temporaries, uses `XSPSRS64`, shared classification macros, and `ieee754sp_format()`.
- Risks: wrapper mapping is subtle; `ieee754sp_nmsub()` passes only `MADDF_NEGATE_PRODUCT`, same as `msubf()`, so semantics rely on naming conventions outside this file. Special cases around infinities and signed zero are manually encoded.
- Study notes: this is one of the densest SP operators because it performs full product-plus-add alignment in widened precision.

## `sources/bpf-next/arch/mips/math-emu/sp_mul.c`
- Purpose: single-precision multiplication.
- Important symbols: `ieee754sp_mul()`.
- Dependencies/integration: class dispatch plus manual 16x16 partial-product multiplication to build a 32-bit high product with sticky bit, then `ieee754sp_format()`.
- Risks: integer multiplication is hand-expanded rather than using wider native multiply, likely for portability/older compiler reasons. Product normalization depends on signed test of `rm`.
- Study notes: unlike FMA, this path stays in 32-bit intermediates after aligning mantissas to the top of the word.

## `sources/bpf-next/arch/mips/math-emu/sp_rint.c`
- Purpose: rounds a single-precision value to an integral floating-point value according to CSR rounding mode.
- Important symbols: `ieee754sp_rint()`.
- Dependencies/integration: clears exceptions, classifies/flushed operand, extracts round/sticky/odd bits, then converts back with `ieee754sp_flong()`.
- Risks: uses `COMPXDP` solely to get a 64-bit `xm` temporary while exploding an SP operand; this is intentional but non-obvious. Inexact exception is raised if any fractional residue exists.
- Study notes: result sign is restored after the integer-to-float reconstruction.

## `sources/bpf-next/arch/mips/math-emu/sp_simple.c`
- Purpose: ABS and NEG implementations, with IEEE754-2008 direct-bit behavior or legacy arithmetic emulation fallback.
- Important symbols: `ieee754sp_neg()`, `ieee754sp_abs()`.
- Dependencies/integration: depends on `ieee754_csr.abs2008`; legacy mode temporarily forces `FPU_CSR_RD` and uses `ieee754sp_add/sub`.
- Risks: legacy behavior mutates `ieee754_csr.rm` transiently, so correctness assumes no reentrancy on the same thread state.
- Study notes: this file shows the mode split between IEEE754-2008 and older MIPS behavior clearly.

## `sources/bpf-next/arch/mips/math-emu/sp_sqrt.c`
- Purpose: single-precision square root using classic bit-by-bit digit recurrence.
- Important symbols: `ieee754sp_sqrt()`.
- Dependencies/integration: classifies operand, handles NaN/Inf/sign special cases, then works directly on raw `x.bits`.
- Risks: bypasses the common `ieee754sp_format()` pipeline and repacks bits manually, so its rounding/exponent logic is self-contained. Negative finite inputs raise invalid and return indefinite NaN.
- Study notes: this file is closer to standalone numeric code than the other operator implementations.

## `sources/bpf-next/arch/mips/math-emu/sp_sub.c`
- Purpose: single-precision subtraction.
- Important symbols: `ieee754sp_sub()`.
- Dependencies/integration: nearly parallel to `sp_add.c`, but with explicit sign inversion of `y` and subtraction-specific special cases.
- Risks: zero result sign depends on rounding mode and operand signs. There is an in-place `SPSIGN(y) ^= 1` fast path when subtracting from zero.
- Study notes: useful to compare with `sp_add.c` to see how infinity and signed-zero cases differ.

## `sources/bpf-next/arch/mips/math-emu/sp_tint.c`
- Purpose: converts single precision to 32-bit signed integer with CSR rounding behavior.
- Important symbols: `ieee754sp_tint()`.
- Dependencies/integration: uses class dispatch, `ieee754si_indef()`, `ieee754si_overflow()`, exception flags, and rounding-state logic.
- Risks: overflow detection is manual and includes a single exact corner case for `-2^31`. Fraction handling is subtle around `xe == -1` and large shifts.
- Study notes: invalid-operation is used for NaN/Inf/out-of-range conversions rather than a distinct overflow exception.

## `sources/bpf-next/arch/mips/math-emu/sp_tlong.c`
- Purpose: converts single precision to 64-bit signed integer.
- Important symbols: `ieee754sp_tlong()`.
- Dependencies/integration: same pattern as `sp_tint.c`, but with 64-bit temp storage and `ieee754di_*` helpers.
- Risks: uses `COMPXDP` again for 64-bit `xm`. Exact `-2^63` is specially permitted; post-round overflow is trapped as invalid.
- Study notes: this is the 64-bit integer counterpart of `sp_tint.c`.

## `sources/bpf-next/arch/mips/mm/Makefile`
- Purpose: selects which MIPS MM/cache/TLB objects build based on CPU and platform config.
- Important symbols/configuration: `CONFIG_CPU_MICROMIPS`, `CONFIG_EVA`, `CONFIG_32BIT/64BIT`, `CONFIG_CPU_R3K_TLB`, `CONFIG_CPU_R4K_CACHE_TLB`, `CONFIG_CPU_CAVIUM_OCTEON`, `CONFIG_SCACHE_DEBUGFS`, `CONFIG_DMA_NONCOHERENT`.
- Dependencies/integration: this file defines which cache backend (`c-r3k.o`, `c-r4k.o`, `c-octeon.o`) and which ioremap implementation participate in the final arch MM layer.
- Risks: object selection encodes platform behavior; wrong config combination changes low-level cache/TLB semantics rather than just features.
- Study notes: use this as the map for how the following MM sources compose.

## `sources/bpf-next/arch/mips/mm/c-octeon.c`
- Purpose: Octeon-specific cache probing, cache flush hooks, and cache-error notifier plumbing.
- Important symbols: `octeon_cache_init()`, `probe_octeon()`, `octeon_flush_icache_all_cores()`, `cache_err_dcache[]`, cache-error notifier registration APIs.
- Dependencies/integration: populates the global cache-op function pointers declared in `cache.c`; ties into Octeon exception vectors from `cex-oct.S`.
- Risks: many flush hooks are intentionally no-ops because hardware coherence/global behavior is assumed. `octeon_flush_kernel_vmap_range()` is `BUG()`, so unsupported callers crash.
- Study notes: unlike `c-r4k.c`, this backend delegates much more to hardware guarantees and SMP IPIs.

## `sources/bpf-next/arch/mips/mm/c-r3k.c`
- Purpose: R2000/R3000-era cache probing and flush implementation.
- Important symbols: `r3k_cache_size()`, `r3k_cache_lsize()`, `r3k_probe_cache()`, `r3k_flush_{i,d}cache_range()`, `r3k_cache_init()`.
- Dependencies/integration: installs legacy cache handlers into the global cache-op pointers; uses direct CP0 status manipulation to isolate caches.
- Risks: heavy use of raw KSEG0 accesses and inline assembly assumes old cache topology. Several higher-level hooks are empty/no-op, reflecting limited hardware capability or requirements.
- Study notes: `r3k___flush_cache_all()` performs real flush; `flush_cache_all` itself is a no-op.

## `sources/bpf-next/arch/mips/mm/c-r4k.c`
- Purpose: main cache backend for R4K-class and many later MIPS CPUs, including SMP behavior, cache probing, DMA cache maintenance, and errata handling.
- Important symbols: `r4k_on_each_cpu()`, `r4k_op_needs_ipi()`, `probe_pcache()`, `setup_scache()`, `r4k_flush_cache_*`, `r4k_dma_cache_*`, `r4k_cache_init()`.
- Dependencies/integration: depends on many CPU feature flags, blast helpers, CM presence, kmap helpers, and TLB/MMU context functions. Installs virtually every arch cache operation used elsewhere.
- Risks: highly feature-conditional and errata-heavy; behavior changes materially by CPU type. Many fast paths depend on aliasing, inclusive-cache, or icache-fill-from-dcache assumptions. Wrong feature detection would cause stale instruction/data visibility bugs.
- Study notes: this is the core cache implementation to understand for modern MIPS builds in this subset.

## `sources/bpf-next/arch/mips/mm/cache.c`
- Purpose: central cache-operation dispatch table, cacheflush syscall, dcache/icache interaction helpers, and protection-map setup.
- Important symbols: global function pointers like `flush_cache_page`, `flush_icache_range`, `flush_data_cache_page`; `SYSCALL_DEFINE3(cacheflush)`; `__flush_dcache_folio_pages()`, `__update_cache()`, `cpu_cache_init()`.
- Dependencies/integration: backend-specific init in `r3k_cache_init()`, `r4k_cache_init()`, or `octeon_cache_init()` fills the function pointers. VM and filesystem paths call the exported helpers.
- Risks: many operations become indirect calls; backend init must happen correctly before use. `cacheflush` syscall ignores the `cache` selector and always flushes user icache range.
- Study notes: this file is the abstraction boundary between generic MM/users and CPU-specific cache logic.

## `sources/bpf-next/arch/mips/mm/cerr-sb1.c`
- Purpose: detailed Sibyte SB1 cache-error decoder and reporter.
- Important symbols: `sb1_cache_error()`, `extract_ic()`, `extract_dc()`, parity/ECC helpers, CP0 error bit definitions, optional bus-watcher integration.
- Dependencies/integration: paired with `cex-sb1.S`, reads raw cache tags/data through cache ops and CP0 registers, may inspect external bus error registers.
- Risks: diagnostic code is architecture-specific and invasive; comments explicitly note unsafe L2 tag access on some errata. Fatal path usually ends in `panic()` or permanent stall.
- Study notes: this is debugging/recovery infrastructure, not steady-state MM logic.

## `sources/bpf-next/arch/mips/mm/cex-gen.S`
- Purpose: generic cache-error exception vector stub.
- Important symbols: `except_vec2_generic`.
- Dependencies/integration: switches KSEG0 to uncached by rewriting `CP0_CONFIG`, then jumps to `cache_parity_error` C handler.
- Risks: tiny early-exception code path; any extra work here risks cache-corruption recursion. Assumes C handler can run after forcing uncached mode.
- Study notes: pure vector glue, intended to fit at the cache error exception slot.

## `sources/bpf-next/arch/mips/mm/cex-oct.S`
- Purpose: Octeon cache-error vector handling with recoverable vs non-recoverable split.
- Important symbols: `except_vec2_octeon`, `handle_cache_err`.
- Dependencies/integration: stores D-cache `CP0_CACHEERR` into `cache_err_dcache[core_id]`, branches to `cache_parity_error_octeon_{recoverable,non_recoverable}` in `c-octeon.c`.
- Risks: comments note erratum-driven ordering: D-cache error must be read before any cache/DRAM access. Nested exceptions go straight to fatal handler.
- Study notes: the two-stage jump keeps the first vector under the size limit.

## `sources/bpf-next/arch/mips/mm/cex-sb1.S`
- Purpose: SB1-specific cache-error vector with optional fast recovery for certain recoverable icache faults.
- Important symbols: `except_vec2_sb1`, `handle_vec2_sb1`.
- Dependencies/integration: may invalidate all ways of an icache set and `eret`, otherwise switches to uncached mode and jumps into `sb1_cache_error()` in C.
- Risks: recovery path avoids clobbering registers by saving `k0/k1` in low memory, which comments admit is vulnerable if another CPU reenters simultaneously. Dcache-recoverable cases are treated as unrecoverable here.
- Study notes: this vector contains more policy than the generic and Octeon variants.

## `sources/bpf-next/arch/mips/mm/context.c`
- Purpose: ASID/MMID allocation, rollover, and context-switch programming for MIPS MMU contexts.
- Important symbols: `get_new_mmu_context()`, `check_mmu_context()`, `check_switch_mmu_context()`, `flush_context()`, `get_new_mmid()`, `mmid_init()`.
- Dependencies/integration: uses CPU feature flags for MMID vs ASID mode, per-CPU `asid_cache`, TLB flush helpers, icache flush, sibling masks, and `TLBMISS_HANDLER_SETUP_PGD`.
- Risks: concurrency is subtle. Fast path uses relaxed atomics and relies on ordered atomic RMW semantics across rollover. Bugs here would manifest as stale TLB entries or wrong address-space reuse.
- Study notes: one of the most concurrency-sensitive files in the subset.

## `sources/bpf-next/arch/mips/mm/dma-noncoherent.c`
- Purpose: non-coherent DMA cache maintenance helpers and arch DMA setup.
- Important symbols: `arch_dma_prep_coherent()`, `arch_dma_set_uncached()`, `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_setup_dma_ops()`, `cpu_needs_post_dma_flush()`.
- Dependencies/integration: delegates actual cache ops to `dma_cache_wback/_inv/_wback_inv`, which are provided by cache backends.
- Risks: post-DMA CPU invalidation is CPU-specific and conservative; missing a required post-DMA flush would expose stale speculative fills. Highmem pages are handled piecemeal through `kmap_atomic`.
- Study notes: the file distinguishes Linux “coherent” terminology from MIPS hardware coherency explicitly.

## `sources/bpf-next/arch/mips/mm/extable.c`
- Purpose: MIPS exception-table fixup dispatch.
- Important symbols: `fixup_exception()`.
- Dependencies/integration: searches generic kernel exception tables using `exception_epc(regs)` and rewrites `regs->cp0_epc` to `fixup->nextinsn`.
- Risks: minimal logic; correctness depends entirely on exception table metadata elsewhere.
- Study notes: this is the kernel-mode recovery hook used by page fault and other exception paths.

## `sources/bpf-next/arch/mips/mm/fault.c`
- Purpose: main MIPS page-fault handler.
- Important symbols: `__do_page_fault()`, `do_page_fault()`, `show_unhandled_signals`, VMALLOC/module fault special cases, `no_context`/`bad_area` handling.
- Dependencies/integration: interacts with kprobes, perf, generic VM fault handling, MIPS RI/XI execute/read checks, `fixup_exception()`, and low-level per-CPU PGD synchronization on 32-bit vmalloc faults.
- Risks: mixes user/kernel fault policy, vmalloc synchronization, and architecture-specific RI/XI rules. Kernel faults fall back to extable recovery or `die()`.
- Study notes: the 32-bit `vmalloc_fault` path mirrors top-level kernel page tables without taking locks.

## `sources/bpf-next/arch/mips/mm/highmem.c`
- Purpose: minimal highmem support exports.
- Important symbols: `highstart_pfn`, `highend_pfn`, `kmap_flush_tlb()`.
- Dependencies/integration: `kmap_flush_tlb()` is a thin wrapper over `flush_tlb_one()`.
- Risks: little local logic; semantics come from callers and TLB backend.
- Study notes: this file exists mostly to provide arch hooks and globals.

## `sources/bpf-next/arch/mips/mm/hugetlbpage.c`
- Purpose: hugepage PTE allocation/lookup helpers for MIPS.
- Important symbols: `huge_pte_alloc()`, `huge_pte_offset()`.
- Dependencies/integration: walks/allocates pgd/p4d/pud/pmd layers and reuses the PMD page as the hugepage PTE area.
- Risks: assumes the hugepage representation maps onto the PMD level cast to `pte_t *`. No size-specific logic is visible beyond the unused `sz` parameter.
- Study notes: intentionally thin glue into the generic hugetlb code.

## `sources/bpf-next/arch/mips/mm/init.c`
- Purpose: broad MIPS MM initialization: zero pages, coherent kmap mappings, highmem/user-page copy helpers, MAAR setup, zone limits, per-CPU setup, initmem freeing, and execmem ranges.
- Important symbols: `arch_setup_zero_pages()`, `kmap_coherent()/kunmap_coherent()`, `copy_user_highpage()`, `copy_to_user_page()`, `maar_init()`, `arch_mm_preinit()`, `setup_per_cpu_areas()`, `swapper_pg_dir`.
- Dependencies/integration: tightly coupled to TLB wiring, MMID support, folio dcache-dirty tracking, memblock, MAAR registers, fixmap layout, and page-copy codegen from `page.c`.
- Risks: coherent kmap path manually inserts/removes wired TLB entries and temporarily switches MMIDs; mistakes would be severe. MAAR setup persists configuration for secondary CPUs through a small recorded array.
- Study notes: this is the arch bring-up backbone for MM state.

## `sources/bpf-next/arch/mips/mm/ioremap.c`
- Purpose: 32-bit-style `ioremap_prot()`/`iounmap()` with KSEG1 fast path and vmalloc fallback.
- Important symbols: `ioremap_prot()`, `iounmap()`, `__ioremap_check_ram()`, `IS_LOW512`, `IS_KSEG1`.
- Dependencies/integration: uses `plat_ioremap()/plat_iounmap()`, `walk_system_ram_range()`, `get_vm_area()`, `ioremap_page_range()`.
- Risks: intentionally rejects mapping ordinary RAM pages to avoid aliasing/data corruption. Before slab availability, non-KSEG early remaps fail with a warning.
- Study notes: uncached low-512MB mappings avoid page tables entirely by returning `CKSEG1ADDR()`.

## `sources/bpf-next/arch/mips/mm/ioremap64.c`
- Purpose: simplified 64-bit `ioremap_prot()`/`iounmap()` implementation.
- Important symbols: `ioremap_prot()`, `iounmap()`.
- Dependencies/integration: uses `IO_BASE` vs `UNCAC_BASE` depending on cache mode, with optional platform override via `plat_ioremap()`.
- Risks: unlike `ioremap.c`, this path does not inspect RAM ownership or allocate vmalloc space; it assumes direct mapped segments are appropriate for the platform.
- Study notes: much thinner than the 32-bit implementation.

## `sources/bpf-next/arch/mips/mm/maccess.c`
- Purpose: arch policy for `copy_from_kernel_nofault_allowed()`.
- Important symbols: `copy_from_kernel_nofault_allowed()`.
- Dependencies/integration: defines “kernel address” as top-bit-set address.
- Risks: deliberately simplistic; only address range is checked, not whether the mapping is safe/present.
- Study notes: this is an arch predicate, not a copy routine.

## `sources/bpf-next/arch/mips/mm/mmap.c`
- Purpose: MIPS-specific unmapped-area selection and cache-color alignment policy for shared mappings.
- Important symbols: `shm_align_mask`, `COLOUR_ALIGN`, `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, `__virt_addr_valid()`.
- Dependencies/integration: alignment depends on cache backend setting `shm_align_mask`; generic VM uses these hooks for `mmap()`.
- Risks: `MAP_SHARED` and file mappings may be rejected for `MAP_FIXED` if color constraints are violated. Top-down allocator falls back bottom-up on failure.
- Study notes: cache alias avoidance is exposed all the way up to user VA selection here.

## `sources/bpf-next/arch/mips/mm/page-funcs.S`
- Purpose: placeholder text for runtime-generated `clear_page`/`copy_page` implementations.
- Important symbols: `__clear_page_start/end`, `__copy_page_start/end`, exported `clear_page`/`copy_page` names or CPU-specific variants under `CONFIG_SIBYTE_DMA_PAGEOPS`.
- Dependencies/integration: `page.c` overwrites the dummy loops with synthesized instructions at boot.
- Risks: available instruction space is fixed by `.space`; code generators in `page.c` must stay within bounds.
- Study notes: assembly here is just a landing zone for the micro-assembler.

## `sources/bpf-next/arch/mips/mm/page.c`
- Purpose: runtime synthesis of optimized `clear_page` and `copy_page` routines, plus Sibyte DMA-based pageops alternative.
- Important symbols: `build_clear_page()`, `build_copy_page()`, prefetch tuning state, label/reloc tables for `uasm`, and optional DMA-backed `clear_page()`/`copy_page()`.
- Dependencies/integration: depends on CPU/cache feature probes, prefetch hints, cache line sizes, R4600 errata handling, and the placeholder text in `page-funcs.S`.
- Risks: generated code size must fit reserved assembly buffers. Tuning is CPU-specific and partly heuristic. Runtime self-modifying code means bugs surface early and catastrophically.
- Study notes: this is performance infrastructure, not VM policy; it tailors the core page ops to detected hardware.


