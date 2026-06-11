## `sources/bpf-next/arch/parisc/kernel/vdso64/vdso64.lds.S`
- Purpose: linker script for the 64-bit PA-RISC vDSO shared object. It fixes ELF format/arch, sets the vDSO load base from `VDSO_LBASE`, lays out text-only/RO sections, defines program headers, and constrains exported ABI symbols through `VERSION`.
- Important symbols/config: `OUTPUT_FORMAT("elf64-hppa-linux")`, `OUTPUT_ARCH(hppa:hppa2.0w)`, `ENTRY(_start)`, `PHDRS { text/note/dynamic/eh_frame_hdr }`, and exported symbols `__kernel_sigtramp_rt64`, `__kernel_restart_syscall64`, `__vdso_gettimeofday`, `__vdso_clock_gettime`. Risk/study notes: `.data`/`.bss` are explicitly discarded, so the vDSO must stay stateless; ABI surface is linker-script enforced, so symbol name changes are user-visible breakage.

## `sources/bpf-next/arch/parisc/kernel/vdso64/vdso64_generic.c`
- Purpose: fallback vDSO implementations for `gettimeofday` and `clock_gettime`; both immediately issue real syscalls instead of reading kernel-provided shared time state.
- Important symbols/deps: `__vdso_gettimeofday`, `__vdso_clock_gettime`, `__NR_gettimeofday`, `__NR_clock_gettime`, and `syscall2(...)` from the PA-RISC syscall ABI headers. Risk/study notes: this is ABI glue, not a performance vDSO; any benefit is mostly symbol availability/compatibility rather than syscall avoidance.

## `sources/bpf-next/arch/parisc/kernel/vdso64/vdso64_wrapper.S`
- Purpose: embeds the built `vdso64.so` blob into the kernel image as page-aligned data and exposes start/end markers for runtime installation.
- Important symbols/deps: `vdso64_start`, `vdso64_end`, `.incbin "arch/parisc/kernel/vdso64/vdso64.so"`, `PAGE_SIZE`, `__PAGE_ALIGNED_DATA`. Risk/study notes: integration depends on the build producing the exact `.so` path; page alignment matters for mapping and size accounting.

## `sources/bpf-next/arch/parisc/kernel/vmlinux.lds.S`
- Purpose: top-level PA-RISC kernel linker script. It selects 32/64-bit ELF format, orders init/text/rodata/data/bss/percpu/unwind regions, places special PA-RISC sections like `.opd/.plt/.dlt`, and discards dynamic-linker sections for static kernel images.
- Important symbols/config: `BSS_FIRST_SECTIONS`, `RO_EXCEPTION_TABLE_ALIGN`, `ENTRY(parisc_kernel_start)`, `KERNEL_BINARY_TEXT_START`, `__init_begin/__init_end`, `_text/_etext/_sdata/_edata/_end`, and 64-bit `__gp` placement before `RO_DATA()`. Risk/study notes: layout is ABI/toolchain-sensitive; comments note a binutils workaround for emitted dynamic sections, and 64-bit GP/opd placement is especially architecture-specific.

## `sources/bpf-next/arch/parisc/lib/Makefile`
- Purpose: build manifest for PA-RISC arch library code, separating always-linked library objects from regular built-in objects.
- Important symbols/config: `lib-y := lusercopy.o bitops.o io.o memset.o memcpy.o ucmpdi2.o delay.o` and `obj-y := iomap.o`. Study notes: `lib-y` members provide common low-level routines used across the architecture; `iomap.o` is built in but not part of the lib archive.

## `sources/bpf-next/arch/parisc/lib/bitops.c`
- Purpose: out-of-line atomic exchange and compare-exchange primitives for PA-RISC, implemented with hashed spinlocks rather than lock-free ISA instructions.
- Important symbols/deps: `__atomic_hash[ATOMIC_HASH_SIZE]` under `CONFIG_SMP`, `__xchg64`, `__xchg32`, `__xchg8`, and generated `__cmpxchg_u64/u32/u16/u8` using `_atomic_spin_lock_irqsave` and `_atomic_spin_unlock_irqrestore`. Risk/study notes: atomicity is serialized via external lock hashing, so performance/scalability depends on hash distribution; comments flag sign-extension ambiguity in `__xchg32/__xchg8`.

## `sources/bpf-next/arch/parisc/lib/delay.c`
- Purpose: microsecond delay implementation using PA-RISC control register 16 as a per-CPU clock source.
- Important symbols/deps: `__cr16_delay`, `__udelay`, `mfctl(16)`, `boot_cpu_data.cpu_hz`, `preempt_disable/enable`, and CPU migration handling via `smp_processor_id()`. Risk/study notes: correctness depends on CR16 monotonic behavior and per-CPU rebasing after migration; 32-bit rollover is called out as acceptable only within bounded delay sizes.

## `sources/bpf-next/arch/parisc/lib/io.c`
- Purpose: out-of-line port I/O block helpers (`ins*`/`outs*`) with explicit alignment-aware packing/unpacking for 8/16/32-bit port streams.
- Important symbols/deps: `insb/insw/insl`, `outsb/outsw/outsl`, `inb/inw/inl`, `outb/outw/outl`, `cpu_to_le16/32`, `le16_to_cpu`, `le32_to_cpu`, plus exported symbols for driver use. Risk/study notes: code is endian- and alignment-sensitive, heavily uses type-punning stores, and has special byte-shuffling paths for odd alignments; this is performance-critical and easy to regress.

## `sources/bpf-next/arch/parisc/lib/iomap.c`
- Purpose: implements Linux `ioread*`/`iowrite*`/`ioport_map` APIs for PA-RISC by tagging indirect addresses into synthetic regions and dispatching through an `iomap_ops` table.
- Important symbols/deps: `INDIRECT_ADDR`, `ADDR_TO_REGION`, `IOPORT_MAP_BASE`, `struct iomap_ops`, `ioport_ops`, `iomem_ops`, `iomap_ops[8]`, and the exported `ioread*`, `iowrite*`, `*_rep`, `ioport_map`, `ioport_unmap`, `pci_iounmap`. Risk/study notes: behavior depends on address-bit encoding rather than explicit object type; direct-access fast paths dereference raw pointers, while indirect paths rely on region table entries `[0]` and `[7]`, so unsupported tagged regions would be unsafe.

## `sources/bpf-next/arch/parisc/lib/lusercopy.S`
- Purpose: assembly user-copy core. `lclear_user` zeroes user memory with fault recovery; `pa_memcpy` is a high-performance, fault-aware copy engine used for user/kernel and kernel/kernel transfers.
- Important symbols/deps: `lclear_user`, `pa_memcpy`, required space registers `sr1/sr2/sr3`, alignment-specialized loops, 64-bit `ldd/std` fast paths under `CONFIG_64BIT`, and many `ASM_EXCEPTIONTABLE_ENTRY` fixups. Risk/study notes: this is ABI- and MMU-sensitive assembly; correctness depends on precise fault labels, space-register setup, and tricky unaligned shift-copy logic.

## `sources/bpf-next/arch/parisc/lib/memcpy.c`
- Purpose: wraps `pa_memcpy` into Linux copy primitives: `raw_copy_to_user`, `raw_copy_from_user`, `memcpy`, and a small nofault policy helper.
- Important symbols/deps: `mtsp(get_kernel_space(), SR_TEMP1/SR_TEMP2)`, `get_user_space()`, `prober_user`, `PAGE_ALIGN_DOWN`, `pa_memcpy`, and exported `raw_copy_to_user`, `raw_copy_from_user`, `memcpy`. Risk/study notes: `raw_copy_from_user` pre-probes each page before copying, so behavior depends on `prober_user`; `copy_from_kernel_nofault_allowed` is intentionally minimal and only rejects near-null addresses.

## `sources/bpf-next/arch/parisc/lib/memset.c`
- Purpose: optimized C `memset` with word-sized filling, destination alignment, and 8-word unrolling.
- Important symbols/deps: `OPSIZ`, `op_t`, replicated fill word `cccc`, then alignment loop, 8x `op_t` bulk loop, 1x `op_t` tail loop, and byte tail. Risk/study notes: straightforward but assumes normal aliasing/alignment behavior for casted stores; performance is architecture-width dependent via `BITS_PER_LONG`.

## `sources/bpf-next/arch/parisc/lib/ucmpdi2.c`
- Purpose: libgcc-style helper for unsigned 64-bit comparison on targets that need an out-of-line routine.
- Important symbols/deps: `__ucmpdi2`, `union ull_union`, and `word_type` from `<linux/libgcc.h>`. Study notes: return convention is GCC helper style (`0` less, `1` equal, `2` greater), so callers depend on this exact encoding.

## `sources/bpf-next/arch/parisc/math-emu/Makefile`
- Purpose: build manifest for PA-RISC floating-point emulation, including many arithmetic/conversion units and selective warning suppression for legacy code.
- Important symbols/config: broad `ccflags-y` warning disables, `obj-y` listing arithmetic/conversion files, `obj-$(CONFIG_MATH_EMULATION) += unimplemented-math-emulation.o`, and `CFLAGS_REMOVE_fpudispatch.o = -Wimplicit-fallthrough`. Risk/study notes: the warning profile signals very old C style and nontrivial cleanup debt; math emulation beyond `FRND` is noted as for older CPUs and conditionally built.

## `sources/bpf-next/arch/parisc/math-emu/cnv_float.h`
- Purpose: conversion macro layer shared by floating/fixed conversion routines. It encodes mantissa extraction, exponent rebiasing, inexact tests, rounding rules, and helper transforms for signed/unsigned 32/64-bit fixed-point values.
- Important symbols/deps: constants `SGL_FX_MAX_EXP`, `DBL_FX_MAX_EXP`, `QUAD_FX_MAX_EXP`; macros like `Sgl_to_dbl_*`, `Dbl_to_sgl_*`, `Int_from_*`, `Dint_from_*`, `Duint_from_*`, `Find_ms_one_bit`, and many rounding/inexact predicates. Risk/study notes: macro-heavy code depends on `float.h`, `sgl_float.h`, and `dbl_float.h` bitfield helpers; operator-precedence and multiple-evaluation hazards are real study points.

## `sources/bpf-next/arch/parisc/math-emu/dbl_float.h`
- Purpose: core macro library for double-precision representation and arithmetic in the emulator. It abstracts field access, normalization, shifts, comparisons, NaN/Inf tests, rounding helpers, overflow/underflow handling, and extended-precision temporary arithmetic.
- Important symbols/deps: `Dbl_*` accessors/mutators, `Twoword_add/subtract`, `Dbl_right_align`, `Dbl_denormalize`, `Dbl_setoverflow`, `Dblext_*` four-word helpers, and dependence on underlying low-level macros like `Deposit_*`, `Shiftdouble`, `Variable_shift_double`, `Rounding_mode()`. Risk/study notes: this header effectively defines the emulator’s arithmetic DSL; many macros mutate arguments and rely on strict calling patterns, so local reasoning requires expanding macros carefully.

## `sources/bpf-next/arch/parisc/math-emu/decode_exc.c`
- Purpose: decodes PA-RISC FPU exception state, optionally emulates unimplemented instructions via `fpudispatch`, then maps resulting conditions to Linux `SIGFPE`/`SIGILL` codes or clears/updates emulated status.
- Important symbols/deps: `decode_fpu`, exception register queue macros (`Excp_type`, `Excp_instr`, `Clear_excp_register`), `Is_tbit_set`, `UNIMPLEMENTEDEXCEPTION`, `UNDERFLOWEXCEPTION`, `OVERFLOWEXCEPTION`, `INVALIDEXCEPTION`, `DIVISIONBYZEROEXCEPTION`, and helpers like `sgl_denormalize`/`dbl_denormalize`. Risk/study notes: control flow is subtle because it intermixes hardware exception queue semantics with software replay; some comments are stale, and the visible `trap_counts` parameter is not meaningfully used by the shown macro.

## `sources/bpf-next/arch/parisc/math-emu/denormal.c`
- Purpose: runtime helpers to denormalize already-produced single/double results and apply final rounding/flag updates after underflow handling.
- Important symbols/deps: `sgl_denormalize`, `dbl_denormalize`, `Sgl_denormalize`/`Dbl_denormalize` macros from headers, `Rounding_mode` conventions, and increment helpers. Risk/study notes: these are thin wrappers around header macros, so most logic lives in macro expansions; correctness depends on carrying `guardbit`, `stickybit`, and sign separately.

## `sources/bpf-next/arch/parisc/math-emu/dfadd.c`
- Purpose: double-precision addition with full IEEE-style special-case handling, denormal support, alignment via an extension word, normalization, rounding, and trap/flag generation.
- Important symbols/deps: `dbl_fadd`, `Dbl_copyfromptr`, NaN/Inf predicates, `Dbl_right_align`, `Dbl_addition`, `Dbl_subtract_withextension`, `Dbl_normalize`, `Dbl_setoverflow`, `Is_*trap_enabled`, `Set_*flag`. Risk/study notes: algorithm is entirely macro-driven and uses old K&R-style definition; the underflow/normalization path is the densest part to study.

## `sources/bpf-next/arch/parisc/math-emu/dfcmp.c`
- Purpose: double-precision compare that sets the condition bit result according to PA-RISC condition encoding, including ordered/unordered NaN behavior.
- Important symbols/deps: `dbl_fcmp`, `Exception(cond)`, `Unordered(cond)`, `Equal/Lessthan/Greaterthan(cond)`, NaN signaling tests, and status updates through `Set_status_cbit`. Risk/study notes: comparison splits on sign, zero, and NaN cases explicitly; correctness depends on the external condition-code macros, not on returning a rich compare enum.

## `sources/bpf-next/arch/parisc/math-emu/dfdiv.c`
- Purpose: double-precision division using a non-restoring divide algorithm after operand normalization and special-case handling.
- Important symbols/deps: `dbl_fdiv`, `Twoword_subtract`, `Twoword_add`, mantissa normalization macros, `guardbit/stickybit/inexact`, `Dbl_denormalize`, and flag/trap helpers. Risk/study notes: division loop is arithmetic-heavy and sensitive to off-by-one normalization/guard-bit handling; underflow logic duplicates the “tiny after rounding” check pattern seen elsewhere.

## `sources/bpf-next/arch/parisc/math-emu/dfmpy.c`
- Purpose: double-precision multiply using a shift-add algorithm that processes four multiplier bits per iteration.
- Important symbols/deps: `dbl_fmpy`, `Dbl_leftshiftby7`, repeated `Twoword_add`, post-product normalization, `guardbit/stickybit/inexact`, and overflow/underflow/rounding helpers. Risk/study notes: manual partial-product assembly and packed guard-bit extraction make this one of the more implementation-specific arithmetic files.

## `sources/bpf-next/arch/parisc/math-emu/dfrem.c`
- Purpose: double-precision remainder operation, effectively computing IEEE-style remainder through repeated subtract/shift steps and quotient-rounding logic.
- Important symbols/deps: `dbl_frem`, normalization of denormals, `Dbl_isnotlessthan`, `Dbl_subtract`, sign inversion helpers, and final underflow handling. Risk/study notes: behavior near half-way quotient cases is encoded manually with `roundup` and sign flipping; this path is less common and worth careful study.

## `sources/bpf-next/arch/parisc/math-emu/dfsqrt.c`
- Purpose: double-precision square root using a digit-by-digit iterative algorithm after rejecting negative inputs and normalizing the operand.
- Important symbols/deps: `dbl_fsqrt`, `newbitp1/newbitp2`, `Dbl_addition`, `Dbl_subtract`, exponent parity handling, and inexact rounding via `guardbit`. Risk/study notes: comments admit the algorithm is non-obvious; understanding the iterative bit-generation loop is the main study task.

## `sources/bpf-next/arch/parisc/math-emu/dfsub.c`
- Purpose: double-precision subtraction, structurally parallel to `dfadd.c` but with opposite-sign/inversion handling adjusted for subtraction semantics.
- Important symbols/deps: `dbl_fsub`, same core macro set as `dfadd.c`, plus `Dbl_invert_sign` in special-case and swap paths. Risk/study notes: much of the risk is duplicated complexity from `dfadd.c`; when studying, compare the `save >= 0` / `save < 0` branches against addition to see how sign drives add-vs-sub magnitude behavior.

## `sources/bpf-next/arch/parisc/math-emu/driver.c`
- Purpose: trap entry glue from kernel exception handling into the PA-RISC math emulator. It copies FP registers into the layout expected by emulator code, calls `decode_fpu`, writes back results, and raises Linux signals if needed.
- Important symbols/deps: `handle_fpe`, `struct pt_regs`, `regs->fr`, `decode_fpu`, `force_sig_fault`, and clearing FP trap bit `regs->fr[0] &= ~(1ULL << 38)` for `SIGFPE`. Risk/study notes: visible call `decode_fpu(frcopy, 0x666)` is notable because the callee signature expects a `trap_counts[]` pointer; safety appears to rely on the shown code not dereferencing it meaningfully.

## `sources/bpf-next/arch/parisc/math-emu/fcnvff.c`
- Purpose: floating-to-floating conversions between single and double formats, including NaN/Inf propagation, denormal normalization, rebiasing, and rounding when reducing precision.
- Important symbols/deps: `sgl_to_dbl_fcnvff`, `dbl_to_sgl_fcnvff`, `Sgl_to_dbl_*`, `Dbl_to_sgl_*`, `Dbl_to_sgl_denormalized`, and trap/flag helpers. Risk/study notes: the double-to-single path is the interesting one because it can underflow/overflow and needs guard/sticky/odd-bit handling.

## `sources/bpf-next/arch/parisc/math-emu/fcnvfu.c`
- Purpose: rounded floating-point to unsigned fixed-point conversions for 32-bit and 64-bit destinations from both single and double sources.
- Important symbols/deps: `sgl_to_sgl_fcnvfu`, `sgl_to_dbl_fcnvfu`, `dbl_to_sgl_fcnvfu`, `dbl_to_dbl_fcnvfu`, plus `Suint_*`, `Duint_*`, `Sgl_isinexact_to_unsigned`, `Dbl_isinexact_to_unsigned`. Risk/study notes: negative inputs saturate to zero with invalid signaling rather than wrapping; rounding mode handling is duplicated across four variants.

## `sources/bpf-next/arch/parisc/math-emu/fcnvfut.c`
- Purpose: truncating floating-point to unsigned fixed-point conversions, parallel to `fcnvfu.c` but without rounding toward current mode.
- Important symbols/deps: same four `*_fcnvfut` entry points, same unsigned fixed-point helpers, and inexact reporting only as a trap/flag side effect. Risk/study notes: simpler than `fcnvfu.c`, but invalid handling for negative/overflow cases remains part of the ABI behavior.

## `sources/bpf-next/arch/parisc/math-emu/fcnvfx.c`
- Purpose: rounded floating-point to signed fixed-point conversions for 32-bit and 64-bit results from single/double inputs.
- Important symbols/deps: four `*_fcnvfx` entry points, `Int_from_*`, `Dint_from_*`, overflow predicates like `Dbl_isoverflow_to_int`, and signed increment/decrement helpers for rounding. Risk/study notes: signed overflow/min-int corner cases are handled manually and repeatedly; this file is a good place to study emulator policy for invalid vs inexact vs saturation.

## `sources/bpf-next/arch/parisc/math-emu/fcnvfxt.c`
- Purpose: truncating floating-point to signed fixed-point conversions, mirroring `fcnvfx.c` but without current-rounding-mode adjustment.
- Important symbols/deps: `*_fcnvfxt` variants, shared signed fixed-point extraction macros, and inexact trap/flag emission on discarded fractional bits. Risk/study notes: this is the “round toward zero” conversion family; compare against `fcnvfx.c` to isolate exactly what rounding-mode support adds.

## `sources/bpf-next/arch/parisc/math-emu/fcnvuf.c`
- Purpose: unsigned fixed-point to floating-point conversions for 32-bit and 64-bit sources into single/double outputs.
- Important symbols/deps: `sgl_to_sgl_fcnvuf`, `sgl_to_dbl_fcnvuf`, `dbl_to_sgl_fcnvuf`, `dbl_to_dbl_fcnvuf`, `Find_ms_one_bit`, `Sgl_roundnearest_from_suint/duint`, `Dbl_roundnearest_from_duint`. Risk/study notes: normalization is done by locating the MSB and left-justifying the integer source; only the narrower output paths need meaningful inexact rounding.

## `sources/bpf-next/arch/parisc/math-emu/fcnvxf.c`
- Purpose: signed fixed-point to floating-point conversions for 32-bit and 64-bit signed integers into single/double outputs.
- Important symbols/deps: `sgl_to_sgl_fcnvxf`, `sgl_to_dbl_fcnvxf`, `dbl_to_sgl_fcnvxf`, `dbl_to_dbl_fcnvxf`, sign extraction via `Int_negate`/`Dint_negate`, `Find_ms_one_bit`, and inexact rounding helpers. Risk/study notes: the sign/magnitude conversion and special `-2**63` style cases are handled through bit-position logic rather than separate wide arithmetic, so macro expansion is important when auditing edge cases.
