## `sources/bpf-next/include/asm-generic/bitops/fls.h`
- Purpose: generic 32-bit `fls()` fallback returning 1-based position of the most-significant set bit, with `0 -> 0`.
- Key symbols: `generic_fls()`, `fls(x)` alias when `__HAVE_ARCH_FLS` is absent; implementation is a branchy binary search over fixed masks.
- Dependencies/integration: pure inline helper intended for `linux/bitops.h` consumers; assumes 32-bit `unsigned int`.
- Risks/study notes: semantics are intentionally Linux-specific, not C builtin semantics; callers must remember result is 1-based.

## `sources/bpf-next/include/asm-generic/bitops/fls64.h`
- Purpose: 64-bit `fls64()` wrapper that adapts to 32-bit or 64-bit `long` ABIs.
- Key symbols/config: `BITS_PER_LONG` selects either split-high-word logic (`fls(h)+32`) or `__fls(x)+1`; compile-time `#error` for unsupported word sizes.
- Dependencies/integration: depends on `asm/types.h`, `fls()`, and `__fls()` from lower-level bitops headers.
- Risks/study notes: behavior differs by ABI path, so correct `BITS_PER_LONG` setup is critical; zero is handled explicitly only on 64-bit path.

## `sources/bpf-next/include/asm-generic/bitops/generic-non-atomic.h`
- Purpose: core non-atomic bit mutation/test helpers used by generic bitops implementations.
- Key symbols: `generic___set_bit`, `generic___clear_bit`, `generic___change_bit`, `generic___test_and_*`, `generic_test_bit`, `generic_test_bit_acquire`, `const_test_bit`; uses `BIT_MASK()`/`BIT_WORD()`.
- Dependencies/integration: only valid via `<linux/bitops.h>`; depends on `linux/bits.h`, `asm/barrier.h`, and `smp_load_acquire()`.
- Risks/study notes: `__`-prefixed mutators are explicitly non-atomic and reorderable; `generic_test_bit()` keeps `volatile` to preserve atomic-read semantics, while `const_test_bit()` intentionally discards it for compile-time optimization.

## `sources/bpf-next/include/asm-generic/bitops/hweight.h`
- Purpose: umbrella include for Hamming-weight/popcount helpers.
- Key symbols: no functions here; just pulls in `arch_hweight.h` and `const_hweight.h`.
- Dependencies/integration: centralizes generic plus arch-specific population-count selection.
- Risks/study notes: behavior is entirely in included headers; this file is a routing layer, not an implementation.

## `sources/bpf-next/include/asm-generic/bitops/instrumented-atomic.h`
- Purpose: sanitizer/KCSAN-instrumented wrappers around atomic bitops.
- Key symbols: `set_bit`, `clear_bit`, `change_bit`, `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`; instrumentation via `instrument_atomic_*` and ordering via `kcsan_mb()`.
- Dependencies/integration: requires arch headers to define `arch_*` bitops; plugs instrumentation into the public atomic bitop API.
- Risks/study notes: ordering semantics are documented here, but correctness still depends on the `arch_*` implementations matching those guarantees.

## `sources/bpf-next/include/asm-generic/bitops/instrumented-lock.h`
- Purpose: instrumented wrappers for lock-style bit operations with acquire/release semantics.
- Key symbols: `clear_bit_unlock`, `__clear_bit_unlock`, `test_and_set_bit_lock`, `xor_unlock_is_negative_byte`.
- Dependencies/integration: depends on `linux/instrumented.h` and arch-provided `arch_*` lock bitops; used by bit-lock and folio wait/unlock paths.
- Risks/study notes: `__clear_bit_unlock` is non-atomic despite release semantics; `xor_unlock_is_negative_byte()` assumes bit 7 carries waiter state.

## `sources/bpf-next/include/asm-generic/bitops/instrumented-non-atomic.h`
- Purpose: instrumented wrappers for non-atomic bitops, including special KCSAN handling for read-modify-write races.
- Key symbols: `___set_bit`, `___clear_bit`, `___change_bit`, `___test_and_*`, `_test_bit`, `_test_bit_acquire`, private `__instrument_read_write_bitop()`.
- Dependencies/integration: depends on `linux/instrumented.h`, `CONFIG_KCSAN_ASSUME_PLAIN_WRITES_ATOMIC`, and arch `arch___*`/`arch_test_bit*`.
- Risks/study notes: instrumentation strategy changes under KCSAN config, so race reports differ by build; `_test_bit*` are treated as atomic reads even though this header is “non-atomic”.

## `sources/bpf-next/include/asm-generic/bitops/le.h`
- Purpose: little-endian bit numbering adapters over native bitops.
- Key symbols/config: `BITOP_LE_SWIZZLE` differs for `__LITTLE_ENDIAN` vs `__BIG_ENDIAN`; wrappers like `test_bit_le`, `set_bit_le`, `test_and_set_bit_le`.
- Dependencies/integration: depends on `asm/types.h`, `asm/byteorder.h`, and base bitops (`test_bit`, `set_bit`, `__set_bit`, etc.).
- Risks/study notes: on big-endian systems the XOR swizzle remaps bit indices within bytes; callers must use these only for little-endian on-memory bit layouts.

## `sources/bpf-next/include/asm-generic/bitops/lock.h`
- Purpose: generic implementations for lock-oriented atomic bit operations.
- Key symbols: `arch_test_and_set_bit_lock`, `arch_clear_bit_unlock`, `arch___clear_bit_unlock`, fallback `arch_xor_unlock_is_negative_byte`.
- Dependencies/integration: relies on `raw_atomic_long_*`, `READ_ONCE`, `BIT_MASK`, `BIT_WORD`, then includes instrumented wrappers to publish final APIs.
- Risks/study notes: fast-path `READ_ONCE(*p) & mask` avoids unnecessary atomics but is only a precheck; unlock variants encode memory-order guarantees that arch overrides must preserve.

## `sources/bpf-next/include/asm-generic/bitops/non-atomic.h`
- Purpose: binds generic non-atomic helpers to `arch_*` names, then exposes the public non-instrumented or instrumented interface.
- Key symbols: macro aliases from `arch___set_bit` to `generic___set_bit`, etc.; includes `non-instrumented-non-atomic.h`.
- Dependencies/integration: bridge layer between raw generic implementations and higher-level bitops API naming.
- Risks/study notes: behavior is almost entirely by aliasing; if another arch header overrides these before inclusion, semantics change.

## `sources/bpf-next/include/asm-generic/bitops/non-instrumented-non-atomic.h`
- Purpose: direct macro mapping from public non-atomic bitop names to `arch_*` implementations when instrumentation is not desired.
- Key symbols: `___set_bit`, `___clear_bit`, `___change_bit`, `___test_and_*`, `_test_bit`, `_test_bit_acquire`.
- Dependencies/integration: consumed after `arch_*` names are defined, typically by `non-atomic.h`.
- Risks/study notes: pure alias layer; no safety checks or barriers are added here.

## `sources/bpf-next/include/asm-generic/bitops/sched.h`
- Purpose: optimized helper for scheduler bitmaps with exactly one of 100 bits guaranteed clear/set per documented usage.
- Key symbols/config: `sched_find_first_bit()` with specialized 64-bit and 32-bit layouts using `__ffs()`.
- Dependencies/integration: depends on `BITS_PER_LONG` and `__ffs`; used in scheduler affinity/bitmap scanning hot paths.
- Risks/study notes: assumes at least one relevant bit is present in the first 100 bits; wrong bitmap shape would make the final `__ffs()` unsafe.

## `sources/bpf-next/include/asm-generic/bitsperlong.h`
- Purpose: defines kernel word-size constants and compile-time consistency checks.
- Key symbols/config: `BITS_PER_LONG`, `BITS_PER_LONG_LONG`, `small_const_nbits()`, checks against `__BITS_PER_LONG`, `sizeof(long)`, and `_Static_assert`.
- Dependencies/integration: pulls UAPI `bitsperlong.h`; fundamental for bitmaps, division helpers, and ABI-sensitive code.
- Risks/study notes: word-size mismatches are deliberately fatal at compile time; one x86-64 consistency check is temporarily disabled, which signals known technical debt.

## `sources/bpf-next/include/asm-generic/bug.h`
- Purpose: generic BUG/WARN infrastructure, bug table metadata, and fallback diagnostics.
- Key symbols/config: `BUGFLAG_*`, `struct bug_entry`, `BUG()`, `BUG_ON()`, `WARN_ON()`, `WARN()`, `WARN_*_ONCE`; behavior heavily gated by `CONFIG_BUG`, `CONFIG_GENERIC_BUG`, verbose options, and arch hooks like `__WARN_FLAGS`.
- Dependencies/integration: depends on compiler helpers, instrumentation guards, `panic`, `printk`, `once_lite`, taint constants, and optional arch-defined warn machinery.
- Risks/study notes: semantics differ materially between `CONFIG_BUG=y/n`; macros are for internal kernel invariants, not user-input validation, and misuse can escalate recoverable issues into panics or taints.

## `sources/bpf-next/include/asm-generic/cache.h`
- Purpose: default cache-line geometry for arches without a custom definition.
- Key symbols: `L1_CACHE_SHIFT 5`, `L1_CACHE_BYTES 32`.
- Dependencies/integration: used by alignment annotations and cache-aware data layout.
- Risks/study notes: this is explicitly a fallback; wrong cache-line size mostly hurts performance/alignment assumptions rather than functionality.

## `sources/bpf-next/include/asm-generic/cacheflush.h`
- Purpose: generic no-op cache/TLB-adjacent flush hooks plus instrumented user-page copy helpers.
- Key symbols: many empty `flush_cache_*` / `flush_icache_*` inlines, `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `copy_to_user_page`, `copy_from_user_page`.
- Dependencies/integration: depends on `linux/instrumented.h`, `memcpy`, and user-access annotations; serves as NOMMU or physically indexed cache fallback.
- Risks/study notes: safe only for architectures where these flushes are unnecessary; if an arch wrongly relies on defaults, executable/user mapping coherency bugs are possible.

## `sources/bpf-next/include/asm-generic/cfi.h`
- Purpose: placeholder for generic Control-Flow Integrity arch hooks.
- Key symbols: none.
- Dependencies/integration: exists so generic include paths succeed even without arch-specific content.
- Risks/study notes: empty by design; any real CFI behavior must come from other headers or arch overrides.

## `sources/bpf-next/include/asm-generic/checksum.h`
- Purpose: generic declarations and small helpers for network checksumming.
- Key symbols: extern `csum_partial`, `ip_fast_csum`, `csum_tcpudp_nofold`, `ip_compute_csum`; inline `csum_fold()` and `csum_tcpudp_magic()`.
- Dependencies/integration: depends on `linux/bitops.h` for `ror32`; used by IP/TCP/UDP stack code.
- Risks/study notes: most heavy lifting is external; `csum_fold()` assumes standard ones-complement folding, so endian/integer-width assumptions must match the rest of the networking stack.

## `sources/bpf-next/include/asm-generic/cmpxchg-local.h`
- Purpose: local (interrupt-disabled) compare-exchange fallbacks for UP or CPU-local atomicity.
- Key symbols: `__generic_cmpxchg_local()`, `__generic_cmpxchg64_local()`, extern `wrong_size_cmpxchg()`.
- Dependencies/integration: uses `raw_local_irq_save/restore` and raw typed loads/stores across sizes 1/2/4/8.
- Risks/study notes: provides no SMP safety; size validation is partly runtime and can trap via `wrong_size_cmpxchg()`.

## `sources/bpf-next/include/asm-generic/cmpxchg.h`
- Purpose: generic UP-only `xchg`/`cmpxchg` framework built on interrupt exclusion.
- Key symbols/config: `__generic_xchg`, `generic_xchg`, `generic_cmpxchg_local`, `generic_cmpxchg64_local`; hard `#error` if `CONFIG_SMP`.
- Dependencies/integration: uses `linux/irqflags.h`, includes `cmpxchg-local.h`, and exposes `arch_xchg`, `arch_cmpxchg*` defaults.
- Risks/study notes: invalid on SMP by design; per-size overrides (`__xchg_u8` etc.) can replace slow fallback paths.

## `sources/bpf-next/include/asm-generic/codetag.lds.h`
- Purpose: linker-script helpers for codetag sections, currently focused on memory-allocation profiling.
- Key symbols/config: `IF_MEM_ALLOC_PROFILING`, `SECTION_WITH_BOUNDARIES`, `CODETAG_SECTIONS()`, `MOD_SEPARATE_CODETAG_SECTIONS()`.
- Dependencies/integration: consumed from linker scripts; emits `__start_*` / `__stop_*` boundaries for module and built-in sections.
- Risks/study notes: section names and boundaries are ABI-like between linker script and runtime scanners; config-gated omission removes sections entirely.

## `sources/bpf-next/include/asm-generic/compat.h`
- Purpose: common 32-bit compat ABI type/layout definitions and argument packing helpers.
- Key symbols/config: `compat_arg_u64*` macros, `compat_*` typedefs, alignment-sensitive `compat_s64/u64`, and IPC/statfs structs like `compat_ipc64_perm`, `compat_msqid64_ds`.
- Dependencies/integration: used by compat syscalls and user/kernel ABI marshalling; behavior depends on endianness and `CONFIG_COMPAT_FOR_U64_ALIGNMENT`.
- Risks/study notes: structure layout here is ABI-critical; changing padding or alignment would break userspace compatibility.

## `sources/bpf-next/include/asm-generic/current.h`
- Purpose: generic `current` task accessor.
- Key symbols: `get_current()` and `current` macro via `current_thread_info()->task`.
- Dependencies/integration: depends on `linux/thread_info.h`; foundational for task-local state access.
- Risks/study notes: only valid in C, not assembly; assumes `thread_info` embeds a `task` pointer.

## `sources/bpf-next/include/asm-generic/delay.h`
- Purpose: generic busy-wait delay API with constant-folded micro/nanosecond paths.
- Key symbols: `udelay()`, `ndelay()`, `UDELAY_CONST_MULT`, `NDELAY_CONST_MULT`, `DELAY_CONST_MAX`; extern architecture hooks `__udelay`, `__ndelay`, `__const_udelay`, `__delay`, plus `__bad_*delay`.
- Dependencies/integration: depends on `linux/math.h` and `vdso/time64.h` constants; common kernel timing primitive for atomic contexts.
- Risks/study notes: compile-time constants above `DELAY_CONST_MAX` intentionally fail; comments note that all busy-wait variants may return early under clock/cache variation.

## `sources/bpf-next/include/asm-generic/device.h`
- Purpose: empty arch-extension structs for `struct device` and platform device data.
- Key symbols: empty `struct dev_archdata`, `struct pdev_archdata`.
- Dependencies/integration: included where core device model expects arch augmentation hooks.
- Risks/study notes: pure ABI padding/extension point; real arches may replace with non-empty definitions.

## `sources/bpf-next/include/asm-generic/div64.h`
- Purpose: generic `do_div()` implementation and constant-divisor optimization for 32-bit systems.
- Key symbols/config: 64-bit simple `do_div`; 32-bit `__div64_const32`, `__arch_xprod_64`, extern `__div64_32`; heavy use of `ilog2`, `is_power_of_2`, and compile-time specialization.
- Dependencies/integration: central arithmetic helper for code needing 64/32 division without native support.
- Risks/study notes: `do_div(n, base)` evaluates `n` multiple times; 32-bit path is subtle and performance-oriented, with overflow/bias logic that is easy to misread but ABI-visible in generated code.

## `sources/bpf-next/include/asm-generic/dma-mapping.h`
- Purpose: default arch DMA ops accessor returning no custom ops.
- Key symbols: `get_arch_dma_ops() -> NULL`.
- Dependencies/integration: lets DMA-mapping core detect absence of arch-specific `dma_map_ops`.
- Risks/study notes: only suitable where generic DMA mapping is sufficient.

## `sources/bpf-next/include/asm-generic/dma.h`
- Purpose: legacy ISA-style DMA declarations and generic defaults.
- Key symbols: `MAX_DMA_ADDRESS PAGE_OFFSET`, extern `request_dma()` / `free_dma()`.
- Dependencies/integration: kept for old drivers/subsystems expecting these symbols even on modern arches without i8237 hardware.
- Risks/study notes: mostly compatibility surface; semantics depend on `kernel/dma.c` or arch overrides.

## `sources/bpf-next/include/asm-generic/early_ioremap.h`
- Purpose: declarations for temporary early-boot physical mappings before normal `ioremap()` is available.
- Key symbols/config: `early_ioremap`, `early_memremap*`, `early_iounmap`, `early_memunmap`; init hooks enabled only with `CONFIG_GENERIC_EARLY_IOREMAP && CONFIG_MMU`.
- Dependencies/integration: used during early boot, firmware parsing, and paging setup.
- Risks/study notes: init hooks degrade to no-ops when unsupported; callers must not assume availability of `copy_from_early_mem()` unless the config path is active elsewhere.

## `sources/bpf-next/include/asm-generic/emergency-restart.h`
- Purpose: generic emergency restart hook.
- Key symbols: `machine_emergency_restart()` forwarding to `machine_restart(NULL)`.
- Dependencies/integration: used by panic/reboot code paths when a fast restart is needed.
- Risks/study notes: relies entirely on `machine_restart()` semantics; no stronger guarantees are added.

## `sources/bpf-next/include/asm-generic/error-injection.h`
- Purpose: infrastructure for whitelisting functions that may be fault-injected.
- Key symbols/config: `EI_ETYPE_*`, `struct error_injection_entry`, `ALLOW_ERROR_INJECTION()`, `override_function_with_return()`; active under `CONFIG_FUNCTION_ERROR_INJECTION`.
- Dependencies/integration: emits `_error_injection_whitelist` section entries consumed by fault-injection runtime.
- Risks/study notes: whitelist metadata is section-based and function-address-based, so LTO/linker transformations matter; when config is off, the API compiles to nothing/no-op.

## `sources/bpf-next/include/asm-generic/exec.h`
- Purpose: minimal generic process-exec hook.
- Key symbols: `arch_align_stack(x) (x)`.
- Dependencies/integration: consumed during `execve` stack setup.
- Risks/study notes: arches needing stack randomization or ABI alignment must override this.

## `sources/bpf-next/include/asm-generic/extable.h`
- Purpose: generic exception-table entry definition and fault-fixup declaration.
- Key symbols: `struct exception_table_entry { insn, fixup; }`, extern `fixup_exception()`.
- Dependencies/integration: core fault handling uses these address pairs to redirect recoverable faults.
- Risks/study notes: layout is low-level ABI between assembler/linker-generated extables and runtime walkers.

## `sources/bpf-next/include/asm-generic/fixmap.h`
- Purpose: helpers for fixed compile-time virtual mappings.
- Key symbols: `__fix_to_virt`, `__virt_to_fix`, checked wrappers `fix_to_virt()`, `virt_to_fix()`, page-attribute defaults, `set_fixmap*` and offset macros.
- Dependencies/integration: depends on `FIXADDR_TOP`, fixed-address enum boundaries, page protections, and arch `__set_fixmap()`.
- Risks/study notes: address/index translation is arithmetic and ABI-sensitive; misuse trips `BUILD_BUG_ON`/`BUG_ON`, and correct page attributes are arch-dependent.

## `sources/bpf-next/include/asm-generic/flat.h`
- Purpose: helpers for FLAT binary relocation address loads/stores from user memory.
- Key symbols/config: `flat_get_addr_from_rp()`, `flat_put_addr_at_rp()`, with aligned `get_user/put_user` fast path gated by `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`.
- Dependencies/integration: depends on `linux/uaccess.h`; used by nommu FLAT loader code.
- Risks/study notes: usercopy failure becomes `-EFAULT`; behavior intentionally differs for arches with poor unaligned access.

## `sources/bpf-next/include/asm-generic/fprobe.h`
- Purpose: generic 64-bit encoding scheme for compact `fprobe` header storage.
- Key symbols/config: `ARCH_DEFINE_ENCODE_FPROBE_HEADER`, `FPROBE_HEADER_MSB_*`, `arch_fprobe_header_encodable`, encode/decode macros; active only under `CONFIG_64BIT`.
- Dependencies/integration: depends on `linux/bits.h` and assumptions about high address bits of `struct fprobe *`.
- Risks/study notes: correctness relies on pointer bit-pattern assumptions (`0xf...` by default); arches with different canonical-address layouts must override.

## `sources/bpf-next/include/asm-generic/ftrace.h`
- Purpose: empty generic placeholder for arches without ftrace-specific additions.
- Key symbols: none.
- Dependencies/integration: keeps `<asm/ftrace.h>` include paths uniform.
- Risks/study notes: real tracing behavior comes from `linux/ftrace.h` or arch overrides, not this file.

## `sources/bpf-next/include/asm-generic/futex.h`
- Purpose: UP/local fallback implementations for futex atomic ops in userspace memory.
- Key symbols/config: macro aliases to `_local` variants when `!CONFIG_SMP`; `futex_atomic_op_inuser_local()`, `futex_atomic_cmpxchg_inatomic_local()`.
- Dependencies/integration: uses `preempt_disable()`, `get_user`, `put_user`, futex op constants, and errno values.
- Risks/study notes: only safe as “atomic” on uniprocessor/preemption-excluded assumptions; faults return `-EFAULT`, unsupported ops return `-ENOSYS`, and contention-based `-EAGAIN` is documented but not produced here.

## `sources/bpf-next/include/asm-generic/getorder.h`
- Purpose: computes buddy-allocation order for a given size.
- Key symbols: `get_order(size)` with constant-folded path and runtime `fls`/`fls64` path.
- Dependencies/integration: depends on `PAGE_SHIFT`, `ilog2`, `fls`, `fls64`; used widely in page allocator callers.
- Risks/study notes: result is undefined for `size == 0`; compile-time zero gets a sentinel-like expression rather than hard failure.

## `sources/bpf-next/include/asm-generic/hardirq.h`
- Purpose: generic per-CPU hardirq accounting layout and bad-IRQ acknowledgment fallback.
- Key symbols/config: `irq_cpustat_t`, `DECLARE_PER_CPU_ALIGNED(irq_stat)`, optional `__nmi_count` under `ARCH_WANTS_NMI_IRQSTAT`, `ack_bad_irq()`.
- Dependencies/integration: used by interrupt entry/exit accounting and generic IRQ code.
- Risks/study notes: fallback `ack_bad_irq()` only logs; real hardware controllers often need arch-specific handling.

## `sources/bpf-next/include/asm-generic/hugetlb.h`
- Purpose: generic hugepage PTE helpers mapping hugepage operations onto normal PTE primitives.
- Key symbols: `huge_pte_write/dirty/mkwrite/...`, `set_huge_pte_at`, `huge_ptep_get_and_clear`, `gigantic_page_runtime_supported`, and many `__HAVE_ARCH_*` override points.
- Dependencies/integration: depends on normal PTE/MM helpers and hugetlb core.
- Risks/study notes: this is a compatibility layer, not a true hugepage page-table implementation; arches with distinct hugepage encodings must override selectively.

## `sources/bpf-next/include/asm-generic/hw_irq.h`
- Purpose: placeholder for low-level IRQ-controller declarations.
- Key symbols: none.
- Dependencies/integration: preserves historical include structure.
- Risks/study notes: new architectures generally do not need it; functionality is elsewhere.

## `sources/bpf-next/include/asm-generic/int-ll64.h`
- Purpose: canonical integer typedefs/macros for ABIs using `long long` as 64-bit type.
- Key symbols: `s8/u8/.../u64` typedefs, `S*_C`/`U*_C` literal macros, includes UAPI base types.
- Dependencies/integration: foundational type header used across arch and core code.
- Risks/study notes: this file shapes kernel scalar type expectations; assembly gets reduced literal macros only.

## `sources/bpf-next/include/asm-generic/io.h`
- Purpose: the main generic MMIO/PIO access layer, including ordering, tracing, repeated accesses, ioremap/ioport fallbacks, and endian conversion.
- Key symbols/config: barriers `__io_*`, raw accessors `__raw_read/write*`, ordered `read*/write*`, relaxed variants, string accessors, port I/O `in*/out*`, `ioremap*`, `ioport_map`, `virt_to_phys`/`phys_to_virt`, `memcpy_*io`; tracing gated by `CONFIG_TRACE_MMIO_ACCESS`.
- Dependencies/integration: depends on page translation macros, endian helpers, `mmiowb`, PCI iomap helpers, optional `CONFIG_GENERIC_IOMAP`, `CONFIG_HAS_IOPORT`, `CONFIG_MMU`, and many arch override points.
- Risks/study notes: this is one of the most integration-heavy headers in the set; ordering semantics differ across normal/relaxed/PIO/MMIO APIs, and NOMMU `ioremap()` being an identity mapping is only valid on suitable platforms.

## `sources/bpf-next/include/asm-generic/ioctl.h`
- Purpose: extends generic UAPI ioctl encoding with kernel-side type-size checking.
- Key symbols: `_IOC_TYPECHECK(t)` using an extern invalid symbol to force compile-time failure.
- Dependencies/integration: included by kernel code constructing ioctl numbers.
- Risks/study notes: relies on `sizeof(t) == sizeof(t[1])` trick to reject non-types/non-arrays; ABI bits still come from UAPI header.

## `sources/bpf-next/include/asm-generic/iomap.h`
- Purpose: declares generic iomap wrappers for opaque iomem cookies that may represent MMIO or PIO.
- Key symbols: `ioread*`, `iowrite*`, endian variants, 64-bit split-order helpers, `_rep` bulk accessors, `ioport_map`, `ioremap_np` fallback.
- Dependencies/integration: included from `<asm/io.h>` when `CONFIG_GENERIC_IOMAP`; implemented elsewhere.
- Risks/study notes: function declarations here define the integration contract; correctness depends on the opaque-cookie encoding strategy matching the implementation.

## `sources/bpf-next/include/asm-generic/irq.h`
- Purpose: generic IRQ-count upper bound and trivial canonicalization.
- Key symbols: default `NR_IRQS 64`, `irq_canonicalize(irq)`.
- Dependencies/integration: used by irq-core sizing and generic code expecting an arch header.
- Risks/study notes: `NR_IRQS` is only a static upper bound; too small breaks mappings, too large wastes memory.

## `sources/bpf-next/include/asm-generic/irq_regs.h`
- Purpose: per-CPU storage for the current interrupt-frame register pointer.
- Key symbols: `DECLARE_PER_CPU(struct pt_regs *, __irq_regs)`, `get_irq_regs()`, `set_irq_regs()`.
- Dependencies/integration: relies on per-CPU accessors; used by tracing, oops, and interrupt-context consumers.
- Risks/study notes: callers must preserve nesting discipline; `set_irq_regs()` returns the old pointer for that reason.

## `sources/bpf-next/include/asm-generic/irq_work.h`
- Purpose: default indication that IRQ-work does not have a dedicated interrupt mechanism.
- Key symbols: `arch_irq_work_has_interrupt() -> false`.
- Dependencies/integration: used by irq_work subsystem to choose polling/self-IPI behavior.
- Risks/study notes: arches with real irq-work interrupts must override.

## `sources/bpf-next/include/asm-generic/irqflags.h`
- Purpose: generic interrupt flag manipulation API skeleton.
- Key symbols: `arch_local_save_flags`, `arch_local_irq_restore`, fallback `arch_local_irq_save/enable/disable`, `arch_irqs_disabled*`, `ARCH_IRQ_DISABLED/ENABLED`.
- Dependencies/integration: core locking/preemption code uses these names; arches must minimally provide save/restore if not overriding all helpers.
- Risks/study notes: the generic model treats flags as a simple enabled/disabled token; richer hardware state requires arch-specific implementations.

## `sources/bpf-next/include/asm-generic/kdebug.h`
- Purpose: minimal die-notifier reason enum.
- Key symbols: `enum die_val { DIE_UNUSED, DIE_OOPS = 1 }`.
- Dependencies/integration: consumed by generic kdebug/die chain code.
- Risks/study notes: intentionally tiny; arches often extend this elsewhere.

## `sources/bpf-next/include/asm-generic/kmap_size.h`
- Purpose: defines `KM_MAX_IDX` for local kmap slot counts.
- Key symbols/config: `KM_MAX_IDX` is `33` with `CONFIG_DEBUG_KMAP_LOCAL`, else `16`.
- Dependencies/integration: affects per-task/local mapping slot allocation.
- Risks/study notes: debug mode reserves guard pages and changes slot geometry, so code relying on fixed counts should not hardcode them.

## `sources/bpf-next/include/asm-generic/kprobes.h`
- Purpose: generic metadata and attributes for kprobe blacklisting and low-level no-probe code.
- Key symbols/config: `NOKPROBE_SYMBOL`, `__kprobes`, `nokprobe_inline`; active under `CONFIG_KPROBES`.
- Dependencies/integration: emits `_kprobe_blacklist` section entries consumed by kprobes core.
- Risks/study notes: section-based blacklist is address-sensitive; comments note very low-level functions should opt out explicitly.

## `sources/bpf-next/include/asm-generic/kvm_para.h`
- Purpose: generic stubs for paravirtual KVM feature queries.
- Key symbols: `kvm_check_and_clear_guest_paused`, `kvm_arch_para_features`, `kvm_arch_para_hints`, `kvm_para_available`, all returning false/0.
- Dependencies/integration: includes UAPI KVM paravirt definitions; callers can compile without arch support.
- Risks/study notes: pure fallback; any caller needing actual KVM hints must expect zeroed behavior here.

## `sources/bpf-next/include/asm-generic/kvm_types.h`
- Purpose: placeholder for arch KVM type additions.
- Key symbols: none.
- Dependencies/integration: keeps include graph stable.
- Risks/study notes: empty by design.

## `sources/bpf-next/include/asm-generic/linkage.h`
- Purpose: placeholder indicating generic linkage defaults live in `linux/linkage.h`.
- Key symbols: none.
- Dependencies/integration: lets arches opt out of extra linkage definitions.
- Risks/study notes: no implementation content.

## `sources/bpf-next/include/asm-generic/local.h`
- Purpose: default `local_t` API implemented on top of `atomic_long_t`.
- Key symbols: `local_t`, `LOCAL_INIT`, `local_read/set/inc/...`, cmpxchg/xchg helpers, and non-atomic `__local_*`.
- Dependencies/integration: used for per-CPU-ish counters where some arches could do cheaper CPU-local atomics.
- Risks/study notes: comments note this generic version is “rather pointless” performance-wise; semantics are correct but not exploiting CPU-local hardware.

## `sources/bpf-next/include/asm-generic/local64.h`
- Purpose: `local64_t` API with either `local_t` reuse on 64-bit or `atomic64_t` on 32-bit.
- Key symbols/config: dual definition paths on `BITS_PER_LONG == 64`; full `local64_*` API plus non-atomic `__local64_*`.
- Dependencies/integration: extends `local_t` semantics to 64-bit counters.
- Risks/study notes: ABI/performance differ between 32-bit and 64-bit builds; the 64-bit path wraps `local_t`, so arch-specific `local_t` optimizations would propagate here.

## `sources/bpf-next/include/asm-generic/logic_io.h`
- Purpose: declarations for indirect/emulated I/O memory mode.
- Key symbols/config: active under `CONFIG_INDIRECT_IOMEM`; redeclares `ioremap`, raw MMIO accessors, and `mem*io`, with fallback requirements enforced when `CONFIG_INDIRECT_IOMEM_FALLBACK`.
- Dependencies/integration: intended to be included from `asm/io.h` so indirect-IOMEM machinery can intercept MMIO operations.
- Risks/study notes: compile-time `#error` guards ensure real fallback paths exist when mixed emulated/real I/O is allowed.

## `sources/bpf-next/include/asm-generic/mcs_spinlock.h`
- Purpose: defines the queue-node structure used by MCS-based spin locks.
- Key symbols: `struct mcs_spinlock { next, locked, count }`.
- Dependencies/integration: used by qspinlock slow paths and generic MCS lock code.
- Risks/study notes: `count` supports nesting behavior referenced in `qspinlock.c`; actual lock/unlock algorithms are elsewhere.

## `sources/bpf-next/include/asm-generic/memory_model.h`
- Purpose: generic PFN/page translations for flatmem and sparsemem variants.
- Key symbols/config: `__pfn_to_page`, `__page_to_pfn`, `pfn_valid`, `for_each_valid_pfn`, `__phys_to_pfn`, `page_to_phys`; behavior selected by `CONFIG_FLATMEM`, `CONFIG_SPARSEMEM_VMEMMAP`, or `CONFIG_SPARSEMEM`.
- Dependencies/integration: foundational MM header for physical-memory model abstraction.
- Risks/study notes: all macros are deeply config- and layout-sensitive; wrong section encoding or PFN offset breaks core memory management.

## `sources/bpf-next/include/asm-generic/mm_hooks.h`
- Purpose: no-op defaults for mmap lifecycle hooks and VMA access checks.
- Key symbols: `arch_dup_mmap()`, `arch_exit_mmap()`, `arch_vma_access_permitted()`.
- Dependencies/integration: included by MMU/NOMMU context headers for arches without extra work.
- Risks/study notes: default access policy is permissive; security-sensitive arches must override `arch_vma_access_permitted()`.

## `sources/bpf-next/include/asm-generic/mmiowb.h`
- Purpose: generic tracking for MMIO write barriers across spinlock handoff.
- Key symbols/config: `mmiowb_set_pending`, `mmiowb_spin_lock`, `mmiowb_spin_unlock`, per-CPU `mmiowb_state`; active only with `CONFIG_MMIOWB`.
- Dependencies/integration: tied to `mmiowb()` implementation, spinlock hooks, and MMIO accessors calling `mmiowb_set_pending()`.
- Risks/study notes: this header only tracks pending writes; correctness depends on archs selecting `ARCH_HAS_MMIOWB` and wiring actual `mmiowb()` behavior.

## `sources/bpf-next/include/asm-generic/mmiowb_types.h`
- Purpose: type definition for per-CPU MMIO write-barrier tracking state.
- Key symbols: `struct mmiowb_state { nesting_count, mmiowb_pending }`.
- Dependencies/integration: used by `mmiowb.h`.
- Risks/study notes: layout is simple but per-CPU and hot-path sensitive.

## `sources/bpf-next/include/asm-generic/mmu.h`
- Purpose: generic `mm_context_t` for NOMMU systems.
- Key symbols/config: `mm_context_t` with `end_brk` and optional FDPIC loadmap fields.
- Dependencies/integration: used in `mm_struct` for NOMMU architectures.
- Risks/study notes: MMU-capable arches need their own richer context type.

## `sources/bpf-next/include/asm-generic/mmu_context.h`
- Purpose: generic no-op MMU context-switch hooks.
- Key symbols: `enter_lazy_tlb`, `init_new_context`, `destroy_context`, `activate_mm`, `deactivate_mm`; `activate_mm` defaults to `switch_mm(prev_mm, next_mm, current)`.
- Dependencies/integration: used by scheduler and exec/mm teardown.
- Risks/study notes: correctness depends on `switch_mm()` existing; MMU arches typically override multiple hooks.

## `sources/bpf-next/include/asm-generic/mmzone.h`
- Purpose: placeholder for arch MM zone additions.
- Key symbols: none.
- Dependencies/integration: keeps include compatibility with zone/memory-model code.
- Risks/study notes: empty.

## `sources/bpf-next/include/asm-generic/module.h`
- Purpose: generic module loader ABI glue for ELF types and optional arch-specific module state.
- Key symbols/config: empty `struct mod_arch_specific` unless `CONFIG_HAVE_MOD_ARCH_SPECIFIC`; `Elf_*` typedef macros switch on `CONFIG_64BIT`.
- Dependencies/integration: consumed by module loader and relocation code.
- Risks/study notes: ELF type macros are ABI-critical for relocation parsing and must match module object format.

## `sources/bpf-next/include/asm-generic/module.lds.h`
- Purpose: placeholder for arch-specific module linker-script sections.
- Key symbols: none.
- Dependencies/integration: included by module linker scripts.
- Risks/study notes: empty default means no arch-added sections.

## `sources/bpf-next/include/asm-generic/mshyperv.h`
- Purpose: large arch-generic interface for Hyper-V guest/root partition interaction.
- Key symbols/config: `struct ms_hyperv_info`, hypercall APIs (`hv_do_hypercall`, fast/rep variants), result helpers, CPU-to-VP mapping, partition-type helpers, extensive `CONFIG_HYPERV`, `CONFIG_MSHV_ROOT`, `CONFIG_HYPERV_VTL_MODE` gating.
- Dependencies/integration: depends on Hyper-V TLFS headers, cpumasks, NUMA, NMI watchdog, per-CPU buffers, device DMA setup, and many runtime globals.
- Risks/study notes: this is a major integration header with ABI-like bitfield/layout contracts; the rep-hypercall loop, VPset construction, and partition-mode conditionals are key study areas.

## `sources/bpf-next/include/asm-generic/msi.h`
- Purpose: generic structure for MSI allocation metadata.
- Key symbols/config: `msi_alloc_info_t`, `NUM_MSI_ALLOC_SCRATCHPAD_REGS`, flags `MSI_ALLOC_FLAGS_PROXY_DEVICE` and `MSI_ALLOC_FLAGS_FIXED_MSG_DATA`; active under `CONFIG_GENERIC_MSI_IRQ`.
- Dependencies/integration: used by MSI domain allocation paths.
- Risks/study notes: scratchpad slots are intentionally generic and arch/domain-specific; changing count impacts callers and embedded assumptions.

## `sources/bpf-next/include/asm-generic/nommu_context.h`
- Purpose: generic NOMMU context-switch glue layered on `mm_hooks` and `mmu_context`.
- Key symbols: no-op `switch_mm()`, includes `asm-generic/mmu_context.h`.
- Dependencies/integration: used by NOMMU architectures instead of full MMU context handling.
- Risks/study notes: correct only because NOMMU lacks address-space switching.

## `sources/bpf-next/include/asm-generic/numa.h`
- Purpose: generic NUMA declarations and no-op fallbacks.
- Key symbols/config: `NR_NODE_MEMBLKS`, `node_distance`, `numa_nodes_parsed`, `node_to_cpumask_map`, `cpumask_of_node`, init/add/remove helpers; mostly under `CONFIG_NUMA`, with optional `CONFIG_NUMA_EMU`.
- Dependencies/integration: ties arch NUMA discovery to generic topology/memory setup.
- Risks/study notes: non-NUMA builds collapse many hooks to no-ops/default node 0, so callers must tolerate that.

## `sources/bpf-next/include/asm-generic/param.h`
- Purpose: kernel timer-frequency constants layered over UAPI values.
- Key symbols: `HZ = CONFIG_HZ`, `USER_HZ = __USER_HZ`, `CLOCKS_PER_SEC`.
- Dependencies/integration: used widely by scheduler/time accounting and userspace-visible conversions.
- Risks/study notes: `HZ` here is internal kernel rate, not always equal to user-facing timing granularity.

## `sources/bpf-next/include/asm-generic/parport.h`
- Purpose: generic ISA/non-PCI parallel-port probe hook.
- Key symbols/config: `parport_pc_find_nonpci_ports()` delegates to `parport_pc_find_isa_ports()` only when `CONFIG_ISA`.
- Dependencies/integration: used by parport PC driver probing logic.
- Risks/study notes: function prototype for `parport_pc_find_isa_ports()` is declared but not defined here; non-ISA builds intentionally probe nothing.

## `sources/bpf-next/include/asm-generic/pci.h`
- Purpose: generic PCI arch policy defaults.
- Key symbols: `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `pcibios_assign_all_busses()`, `ARCH_GENERIC_PCI_MMAP_RESOURCE`, optional `pci_proc_domain()`.
- Dependencies/integration: consumed by PCI core and `/proc` rendering.
- Risks/study notes: default “assign all busses” assumes firmware may not initialize PCI; arches/bootloaders can override.

## `sources/bpf-next/include/asm-generic/pci_iomap.h`
- Purpose: declarations/fallbacks for mapping PCI BARs and I/O ports.
- Key symbols/config: `pci_iomap*`, `pci_iounmap`, `__pci_ioport_map`; behavior varies with `CONFIG_PCI`, `CONFIG_GENERIC_PCI_IOMAP`, `CONFIG_NO_GENERIC_PCI_IOPORT_MAP`, `CONFIG_HAS_IOPORT_MAP`.
- Dependencies/integration: bridge between PCI resources and generic I/O access APIs.
- Risks/study notes: non-PCI generic fallback returns `NULL`, so callers must handle mapping failure cleanly.

## `sources/bpf-next/include/asm-generic/percpu.h`
- Purpose: generic per-CPU address-space qualifiers, offset calculation, and fallback implementations of raw/this_cpu operations.
- Key symbols/config: `__percpu_qual`, `per_cpu_offset`, `my_cpu_offset`, `arch_raw_cpu_ptr`, many `raw_cpu_*` and `this_cpu_*` helpers including cmpxchg/try_cmpxchg; behavior differs with `CONFIG_SMP` and `CONFIG_DEBUG_PREEMPT`.
- Dependencies/integration: fundamental to all per-CPU storage access across the kernel.
- Risks/study notes: fallback ops often disable preemption or IRQs, so they are correct but not cheap; this file is central to concurrency semantics and codegen quality.

## `sources/bpf-next/include/asm-generic/pgalloc.h`
- Purpose: generic page-table allocation/free helpers for all page-table levels.
- Key symbols/config: `GFP_PGTABLE_*`, `pte_alloc_one*`, `pmd_alloc_one`, `pud_alloc_one`, `p4d_alloc_one`, `__pgd_alloc`, and matching frees; active under `CONFIG_MMU`, with many `__HAVE_ARCH_*` overrides.
- Dependencies/integration: depends on `ptdesc`/pagetable allocator APIs, constructors/destructors, `init_mm`, folded-level helpers, and allocation hooks.
- Risks/study notes: page-table object lifecycle is subtle and constructor-dependent; kernel-vs-user allocation flags and folded-level conditions are the main study points.

## `sources/bpf-next/include/asm-generic/pgtable-nop4d.h`
- Purpose: folded `p4d` layer for architectures without a real P4D level.
- Key symbols: `__PAGETABLE_P4D_FOLDED`, `typedef struct { pgd_t pgd; } p4d_t`, trivial `pgd_*` checks, `p4d_offset()`, no-op alloc/free/populate macros.
- Dependencies/integration: lets generic MM code compile against a uniform page-table hierarchy.
- Risks/study notes: all operations are conceptual aliases into the PGD; code must not assume a separate allocation exists.

## `sources/bpf-next/include/asm-generic/pgtable-nopmd.h`
- Purpose: folded `pmd` layer for architectures without a real PMD level.
- Key symbols: `__PAGETABLE_PMD_FOLDED`, `pmd_t` wrapping `pud_t`, trivial `pud_*` checks, `pmd_offset()`, no-op/free stubs.
- Dependencies/integration: includes `pgtable-nopud.h`; composes hierarchical folding.
- Risks/study notes: same conceptual caveat as other folded layers: page-table walking code sees a level that does not physically exist.

## `sources/bpf-next/include/asm-generic/pgtable-nopud.h`
- Purpose: folded `pud` layer for architectures without a real PUD level.
- Key symbols: `__PAGETABLE_PUD_FOLDED`, `pud_t` wrapping `p4d_t`, trivial `p4d_*` checks, `pud_offset()`, no-op alloc/free/populate.
- Dependencies/integration: includes `pgtable-nop4d.h`; standardizes hierarchy depth.
- Risks/study notes: intended for generic MM code compatibility, not independent behavior.

## `sources/bpf-next/include/asm-generic/pgtable_uffd.h`
- Purpose: generic userfaultfd write-protect capability query and no-op fallbacks.
- Key symbols/config: `pgtable_supports_uffd_wp()`, `uffd_supports_wp_marker()`, and `pte/pmd_*uffd_wp*` helpers returning unchanged values when `CONFIG_HAVE_ARCH_USERFAULTFD_WP` is absent.
- Dependencies/integration: used by mm/userfaultfd code to gate write-protect markers and bit operations.
- Risks/study notes: architecture support is both compile-time and potentially runtime via `pgtable_supports_uffd_wp()` override.

## `sources/bpf-next/include/asm-generic/preempt.h`
- Purpose: generic preemption-count access/manipulation and scheduling hooks.
- Key symbols/config: `preempt_count()`, `preempt_count_ptr()`, `init_task_preempt_count`, `should_resched()`, `__preempt_count_add/sub`, `__preempt_count_dec_and_test`, and `__preempt_schedule*` selection under `CONFIG_PREEMPTION`/dynamic preemption configs.
- Dependencies/integration: depends on `thread_info`, `tif_need_resched()`, and scheduler entry points.
- Risks/study notes: `set_preempt_need_resched`/`clear_*` are empty here, so this generic model relies on separate thread-flag state rather than embedding a resched bit into the preempt counter.

## `sources/bpf-next/include/asm-generic/qrwlock.h`
- Purpose: generic queued reader-writer lock algorithms.
- Key symbols: state masks `_QW_*`, reader bias `_QR_BIAS`, `queued_read/write_{lock,trylock,unlock}`, `queued_rwlock_is_contended`, and `arch_*` remaps.
- Dependencies/integration: uses `atomic_t`, memory barriers, `arch_spin_is_locked`, and external slowpaths.
- Risks/study notes: fairness and progress depend on the underlying spinlock implementation meeting documented properties; lock state is compact and bit-packed, so mask math matters.

## `sources/bpf-next/include/asm-generic/qrwlock_types.h`
- Purpose: storage layout for queued rwlocks.
- Key symbols: `arch_rwlock_t` union of `atomic_t cnts` with endian-sensitive byte view exposing `wlocked`, plus `wait_lock`; `__ARCH_RW_LOCK_UNLOCKED`.
- Dependencies/integration: used by `qrwlock.h` and spinlock types.
- Risks/study notes: endian-specific byte layout is part of the algorithm contract with `queued_write_unlock()` and related code.

## `sources/bpf-next/include/asm-generic/qspinlock.h`
- Purpose: generic queued spinlock fast-path API and arch remapping.
- Key symbols: `queued_spin_is_locked`, `queued_spin_value_unlocked`, `queued_spin_is_contended`, `queued_spin_trylock`, `queued_spin_lock`, `queued_spin_unlock`, `virt_spin_lock`.
- Dependencies/integration: depends on `qspinlock_types.h`, atomic acquire/cmpxchg semantics, and external `queued_spin_lock_slowpath()`.
- Risks/study notes: comments explicitly warn about strong atomic-progress and mixed-size-atomic requirements; unsuitable arches should prefer ticket locks.

## `sources/bpf-next/include/asm-generic/qspinlock_types.h`
- Purpose: packed lock-word layout for queued spinlocks.
- Key symbols: `arch_spinlock_t` union exposing `val`, `locked`, `pending`, `tail`, plus masks/offsets `_Q_*` and `__ARCH_SPIN_LOCK_UNLOCKED`.
- Dependencies/integration: foundational data layout for qspinlock algorithm and BTF/debug tools.
- Risks/study notes: layout depends on endianness and `CONFIG_NR_CPUS`; these bitfields are effectively ABI between fast path and slow path.

## `sources/bpf-next/include/asm-generic/resource.h`
- Purpose: generic initial `rlimit` table for the init task.
- Key symbols: `INIT_RLIMITS` macro populating all `RLIMIT_*` slots.
- Dependencies/integration: depends on UAPI resource constants and other limit macros like `_STK_LIM`, `INR_OPEN_CUR`, `MLOCK_LIMIT`.
- Risks/study notes: boot-time defaults here shape process limits globally until changed; values are policy, not mechanism.

## `sources/bpf-next/include/asm-generic/rqspinlock.h`
- Purpose: resilient spinlock API with timeout/deadlock-detection support, optionally layered on queued spinlocks.
- Key symbols/config: `struct rqspinlock`, BPF-visible `struct bpf_res_spin_lock`, per-CPU `rqspinlock_held_locks`, helpers `grab_held_lock_entry`, `release_held_lock_entry`, `res_spin_lock/unlock`, `raw_res_spin_lock*`; behavior differs with `CONFIG_QUEUED_SPINLOCKS`.
- Dependencies/integration: depends on atomics, per-CPU ops, preemption/IRQ control, time constants, and optional qspinlock slowpath.
- Risks/study notes: comments document NMI/reentrancy and ABBA/AA detection subtleties; held-lock stack ordering is intentionally simple and forbids out-of-order unlocks.

## `sources/bpf-next/include/asm-generic/runtime-const.h`
- Purpose: fallback runtime-constant API when an arch lacks special support.
- Key symbols: `runtime_const_ptr`, `runtime_const_shift_right_32`, `runtime_const_init`.
- Dependencies/integration: lets users write against runtime-const interfaces without arch-specific patching.
- Risks/study notes: all operations devolve to normal symbol access, so there is no dynamic patching or late binding here.

## `sources/bpf-next/include/asm-generic/rwonce.h`
- Purpose: generic `READ_ONCE`/`WRITE_ONCE` semantics and nocheck variants.
- Key symbols: `compiletime_assert_rwonce_type`, `__READ_ONCE`, `READ_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, `read_word_at_a_time`.
- Dependencies/integration: depends on compiler type helpers and KASAN/KCSAN checks; foundational for low-level concurrency code.
- Risks/study notes: supported sizes are restricted to native words or `long long`; `__READ_ONCE` may tear, while `READ_ONCE` only constrains compiler behavior, not full memory ordering.

## `sources/bpf-next/include/asm-generic/seccomp.h`
- Purpose: generic syscall-number aliases used by seccomp “mode 1” strict filter setup.
- Key symbols/config: `__NR_seccomp_{read,write,exit,sigreturn}` and compat 32-bit variants, plus `get_compat_mode1_syscalls()` under `CONFIG_COMPAT`.
- Dependencies/integration: depends on `linux/unistd.h`; seccomp core uses these syscall numbers to enforce the strict allowlist.
- Risks/study notes: if an arch has nonstandard syscall numbering for strict-mode calls, it must override these macros.

## `sources/bpf-next/include/asm-generic/sections.h`
- Purpose: declarations for linker section boundaries plus helpers to test whether addresses/ranges fall in key kernel sections.
- Key symbols: many extern boundary symbols (`_stext`, `__init_begin`, `__start_rodata`, etc.), function-descriptor helpers, `memory_contains`, `memory_intersects`, `is_kernel_*` helpers.
- Dependencies/integration: tightly coupled to linker scripts and optional `CONFIG_HAVE_FUNCTION_DESCRIPTORS`.
- Risks/study notes: section boundary symbols are low-level ABI between linker and runtime; helper arithmetic assumes plain pointer comparisons over kernel virtual address space.

## `sources/bpf-next/include/asm-generic/serial.h`
- Purpose: default base baud definition for 8250-style UARTs.
- Key symbols: `BASE_BAUD (1843200 / 16)`.
- Dependencies/integration: used by serial drivers expecting traditional PC UART clocking.
- Risks/study notes: purely a legacy default; non-PC UART hardware should not rely on it.

## `sources/bpf-next/include/asm-generic/set_memory.h`
- Purpose: declarations for changing page permissions/attributes on kernel memory.
- Key symbols: `set_memory_ro/rw/x/nx`.
- Dependencies/integration: consumed by code patching, module loader, BPF JIT, etc.; implementation is arch-specific elsewhere.
- Risks/study notes: interface is small but security-critical; semantics depend entirely on arch backend.

## `sources/bpf-next/include/asm-generic/shmparam.h`
- Purpose: shared-memory attach alignment default.
- Key symbols: `SHMLBA PAGE_SIZE`.
- Dependencies/integration: used by SysV SHM code and ABI checks.
- Risks/study notes: arches with stricter cache aliasing or MMU constraints often need a larger value.

## `sources/bpf-next/include/asm-generic/signal.h`
- Purpose: generic signal header wrapper adding arch sigcontext include.
- Key symbols: includes UAPI signal definitions and `asm/sigcontext.h`, undefines `__HAVE_ARCH_SIG_BITOPS`.
- Dependencies/integration: used by signal handling and ABI-facing code.
- Risks/study notes: this file mostly shapes include ordering and feature selection; actual signal layout comes from included headers.

## `sources/bpf-next/include/asm-generic/simd.h`
- Purpose: generic predicate for whether SIMD instructions/registers may be used in current context.
- Key symbols: `may_use_simd()` returning `!in_interrupt()`.
- Dependencies/integration: depends on scheduler/preemption headers and interrupt-context detection.
- Risks/study notes: intentionally conservative default; arches with lazy save/restore or kernel SIMD management may need stricter rules.

## `sources/bpf-next/include/asm-generic/softirq_stack.h`
- Purpose: dispatches softirq handling to an arch-provided dedicated stack or the generic inline path.
- Key symbols/config: `do_softirq_own_stack()`, no-op wrapper to `__do_softirq()` unless `CONFIG_SOFTIRQ_ON_OWN_STACK`.
- Dependencies/integration: used by interrupt/softirq entry code.
- Risks/study notes: stack-overflow resilience depends on enabling and implementing the own-stack path.

## `sources/bpf-next/include/asm-generic/spinlock.h`
- Purpose: generic spinlock umbrella selecting ticket spinlocks plus queued rwlocks.
- Key symbols: includes `ticket_spinlock.h` and `asm/qrwlock.h`.
- Dependencies/integration: provides the default `asm/spinlock.h` contents for simple architectures.
- Risks/study notes: lock algorithm choice here is policy; qspinlock users would instead include different headers.

## `sources/bpf-next/include/asm-generic/spinlock_types.h`
- Purpose: generic spinlock type umbrella.
- Key symbols: includes `qspinlock_types.h` and `qrwlock_types.h`.
- Dependencies/integration: centralizes architecture lock type definitions.
- Risks/study notes: type choice is coupled to the lock algorithm headers included elsewhere.

## `sources/bpf-next/include/asm-generic/statfs.h`
- Purpose: generic kernel `fsid_t` binding over UAPI `statfs` definitions.
- Key symbols: `typedef __kernel_fsid_t fsid_t`.
- Dependencies/integration: filesystem/statfs code expects this kernel-visible alias.
- Risks/study notes: minimal ABI wrapper only.

## `sources/bpf-next/include/asm-generic/string.h`
- Purpose: placeholder noting generic string routines are provided by `lib/string.c`.
- Key symbols: none.
- Dependencies/integration: arches can override with optimized `memcpy`/`memset`.
- Risks/study notes: no implementation here.

## `sources/bpf-next/include/asm-generic/switch_to.h`
- Purpose: generic `switch_to` macro wrapper around out-of-line context switch routine.
- Key symbols: extern `__switch_to()`, macro `switch_to(prev, next, last)`.
- Dependencies/integration: scheduler/task switch path uses this contract.
- Risks/study notes: correctness depends on assembly implementation of `__switch_to`; macro preserves conventional calling shape.

## `sources/bpf-next/include/asm-generic/syscall.h`
- Purpose: documents and declares the arch contract for tracing/manipulating in-flight syscalls.
- Key symbols: prototypes for `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value`, `syscall_get_arguments`, `syscall_set_arguments`, `syscall_get_arch`.
- Dependencies/integration: ptrace, seccomp, audit, and syscall tracing depend on these arch implementations.
- Risks/study notes: comments are the most important content here; they define locking and task-state preconditions, making this file more interface spec than implementation.

## `sources/bpf-next/include/asm-generic/syscalls.h`
- Purpose: generic syscall prototype declarations for common arch-overridable syscalls.
- Key symbols: `sys_mmap2`, `sys_mmap`, `sys_rt_sigreturn`.
- Dependencies/integration: allows archs with differing calling conventions to override by defining these names first.
- Risks/study notes: prototype compatibility is ABI-critical for syscall entry code generation.

## `sources/bpf-next/include/asm-generic/text-patching.h`
- Purpose: placeholder for arch text-patching hooks.
- Key symbols: none.
- Dependencies/integration: lets include paths exist even if an arch has no generic text patching support.
- Risks/study notes: empty.

## `sources/bpf-next/include/asm-generic/thread_info_tif.h`
- Purpose: generic thread-information flag numbering and masks.
- Key symbols: `TIF_*` and `_TIF_*` for resched, signals, uprobe, patching, RSEQ, hrtimer rearm, plus optional lazy/polling/restore-sigmask bits.
- Dependencies/integration: used by low-level entry/exit, scheduler, signal delivery, livepatch, and restartable-sequences code.
- Risks/study notes: bit positions are ABI-like within kernel low-level code; comments reserve bits 16-31 for arch-specific use.

## `sources/bpf-next/include/asm-generic/ticket_spinlock.h`
- Purpose: generic ticket-based spinlock implementation and arch remapping.
- Key symbols: `ticket_spin_lock`, `ticket_spin_trylock`, `ticket_spin_unlock`, `ticket_spin_value_unlocked`, `ticket_spin_is_locked`, `ticket_spin_is_contended`.
- Dependencies/integration: depends on atomic fetch-add/cmpxchg, subword release stores, and `arch_spinlock_t` layout from `spinlock_types.h`.
- Risks/study notes: comments spell out strong forward-progress and memory-model assumptions; architectures lacking safe mixed-size atomics or RCsc hot paths should not use it.

## `sources/bpf-next/include/asm-generic/timex.h`
- Purpose: generic cycle-counter fallback and timer-calibration hint policy.
- Key symbols: `typedef unsigned long cycles_t`, `get_cycles() -> 0`, `#undef ARCH_HAS_READ_CURRENT_TIMER`.
- Dependencies/integration: timekeeping and delay calibration code consult these hooks.
- Risks/study notes: returning `0` disables any meaningful cycle timing; arches with real counters should override.

## `sources/bpf-next/include/asm-generic/tlb.h`
- Purpose: comprehensive generic MMU-gather/TLB-shootdown framework, including range tracking, delayed page-table/page freeing, and config-dependent batching behavior.
- Key symbols/config: `struct mmu_gather`, `tlb_*` lifecycle helpers, table/page removal helpers, range tracking (`start/end`, `cleared_*`, `freed_tables`), flush selection under `CONFIG_MMU_GATHER_*`, optional RCU table freeing, rmap delay, hugepage/unshared-table helpers.
- Dependencies/integration: deeply tied to `mm`, `swap`, `hugetlb`, `cacheflush`, `tlbflush`, page-table alloc/free APIs, and arch flush hooks.
- Risks/study notes: this is the most concurrency- and ordering-sensitive header in the group; the comments are essential because they define the free-vs-invalidate contract and many arch opt-in semantics.

## `sources/bpf-next/include/asm-generic/tlbflush.h`
- Purpose: NOMMU-only dummy TLB flush header.
- Key symbols/config: compile-time `#error` if `CONFIG_MMU`; `flush_tlb_mm()` calls `BUG()`.
- Dependencies/integration: included by generic code on NOMMU builds.
- Risks/study notes: intentionally unusable for MMU systems; any accidental inclusion there is trapped early.

## `sources/bpf-next/include/asm-generic/topology.h`
- Purpose: generic non-NUMA topology defaults.
- Key symbols: fallback `cpu_to_node`, `cpu_to_mem`, `cpumask_of_node`, `pcibus_to_node`, `cpumask_of_pcibus`, `set_*` no-ops.
- Dependencies/integration: used by scheduler, memory policy, and PCI locality code when NUMA is absent or memoryless-node support is absent.
- Risks/study notes: defaults collapse topology to node 0 or “all CPUs”; locality-sensitive code must tolerate that.

## `sources/bpf-next/include/asm-generic/trace_clock.h`
- Purpose: placeholder for arch-specific trace clock registration.
- Key symbols: empty `ARCH_TRACE_CLOCKS` default.
- Dependencies/integration: used by ftrace/trace clock enumeration.
- Risks/study notes: arches can append extra clocks by defining the macro before inclusion.
