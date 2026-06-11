## `sources/bpf-next/arch/parisc/math-emu/float.h`
- Purpose: central PA-RISC math-emulation ABI/header; defines raw layouts for single/double/quad floats, temporary extended formats, fixed-point helper structs, FP status/exception register bitfields, rounding/exception constants, and opcode/class IDs used by the emulation routines.
- Key symbols/deps: includes [fpbits.h], [hppa.h], and `fpu.h` via `#define LOCORE`; exposes dense macros like `S*`/`D*` accessors, `Deposit_*`, `Is_*`, `Rounding_mode()`, trap/flag setters, `quad_floating_point`, `dblwd`, `quadwd`, and precision constants such as `SGL_P`, `DBL_BIAS`, `QUAD_EMAX`.
- Integration/risks/study notes: this header is the contract layer every arithmetic file builds on, and it assumes a `status` pointer is in scope for `Fpustatus_register`; heavy macro use, global names (`FALSE`, `NULL`, `VOID`), and legacy type aliases make side effects and namespace collisions easy, so reading callers with macro expansion in mind is important.

## `sources/bpf-next/arch/parisc/math-emu/fmpyfadd.c`
- Purpose: implements fused multiply-add for PA-RISC opcode `0x2E`: `dbl_fmpyfadd`, `dbl_fmpynfadd`, `sgl_fmpyfadd`, and `sgl_fmpynfadd`, including exact multiply in extended precision followed by add/subtract, rounding, and exception reporting.
- Key symbols/deps: depends on `float.h`, `sgl_float.h`, and `dbl_float.h`; uses extended-format helpers (`Dblext_*`, `Sglext_*`), status macros (`Is_*trap_enabled`, `Set_*flag`), and fused-op exception codes (`OPC_2E_*`); special handling covers NaNs, infinities, zeros, denormals, magnitude swapping, alignment caps (`DBLEXT_THRESHOLD`, `SGLEXT_THRESHOLD`), and round-to-mode logic.
- Integration/risks/study notes: `fpudispatch.c` calls these directly for major opcode `0x2E`; the file has large duplicated single/double and negate/non-negate bodies plus legacy K&R-style definitions for three functions, so maintenance risk is high; study the multiply stage, `save`-based sign/magnitude flow, and the `round:` block first, because that is where precision and exception behavior converge.

## `sources/bpf-next/arch/parisc/math-emu/fpbits.h`
- Purpose: provides the primitive bitfield extraction/masking/deposit macros on which the entire math-emulation bit layout is built.
- Key symbols/deps: `HOSTWDSZ` defaults to `32`; core macros are `Bitfield_extract`, `Bitfield_signed_extract`, `Bitfield_mask`, and `Bitfield_deposit`; comments document the assumption that bit 0 is the MSB of a 32-bit quantity.
- Integration/risks/study notes: all `S*`, `D*`, status-register, and instruction-field accessors in other headers expand through these macros; arguments may be evaluated multiple times and semantics rely on host/compiler shift behavior matching the documented 32-bit model, so this is foundational but brittle code.

## `sources/bpf-next/arch/parisc/math-emu/fpu.h`
- Purpose: defines FPU capability/version flags and constants needed by the emulation/dispatch code to distinguish PA83/PA89/PA2.0 and Timex/Rolex extensions.
- Key symbols/deps: `PA83_FPU_FLAG`, `PA89_FPU_FLAG`, `PA2_0_FPU_FLAG`, `TIMEX_EXTEN_FLAG`, `ROLEX_EXTEN_FLAG`, `EM_FPU_TYPE_OFFSET`, `EMULATION_VERSION`, plus `ROLEX_POTENTIAL_KEY_FLAGS` and `TIMEX_POTENTIAL_KEY_FLAGS`.
- Integration/risks/study notes: `float.h` includes this in a stripped-down mode and `fpudispatch.c` uses the flags to decode instruction variants and compare-queue behavior; several macros reference external PA-RISC platform definitions not shown here, so this header is configuration glue rather than standalone logic.

## `sources/bpf-next/arch/parisc/math-emu/fpudispatch.c`
- Purpose: decodes trapped PA-RISC FP/coproc instructions and routes them to the correct emulation helper; also synthesizes Linux-side FPU type flags and updates comparison status semantics.
- Key symbols/deps: exports `fpudispatch()` and `emfpudispatch()`; private decoders `decode_0c`, `decode_0e`, `decode_06`, `decode_26`, `decode_2e`; depends on `float.h`, Linux kernel headers, `boot_cpu_data`, and many arithmetic helpers such as `sgl_fadd`, `dbl_fdiv`, `sgl_fcmp`, `dbl_fmpyfadd`.
- Integration/risks/study notes: this is the integration hub between trap handling and software FP implementations, with register-index decoding, `fr0` remapping to `fpzeroreg`, class/subop/fmt interpretation, and architecture-specific compare-queue updates in `update_status_cbit`; it contains hardening for malformed instructions, but also many impossible-path `BUG()`s and some special cases worth tracing carefully, especially Timex/Rolex `FMPYCFXT` handling and PA2.0 class-1 subop decoding.

## `sources/bpf-next/arch/parisc/math-emu/frnd.c`
- Purpose: rounds single and double floating-point values to integral floating-point values according to the current FP rounding mode.
- Key symbols/deps: exports `sgl_frnd` and `dbl_frnd`; depends on `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`; uses macros like `*_isinexact_to_fix`, `*_isone_roundbit`, `*_isone_stickybit`, `Rounding_mode()`, and inexact/invalid trap/flag helpers.
- Integration/risks/study notes: dispatched from `fpudispatch.c` for `FRND`; logic is split into exponent-large, exponent-nonnegative, and exponent-negative cases, preserving NaN/Inf handling and status bits; quad support is mentioned in comments but not implemented in visible code, so callers only have single/double coverage here.

## `sources/bpf-next/arch/parisc/math-emu/hppa.h`
- Purpose: supplies low-level doubleword shift-composition macros used when moving bits across 32-bit word boundaries.
- Key symbols/deps: `Shiftdouble`, `Variableshiftdouble`, and `Variable_shift_double`.
- Integration/risks/study notes: these macros are reused heavily by extended-precision helpers in `sgl_float.h` and likely `dbl_float.h`; correctness depends on the documented range restrictions for `amount`, which are comments only and not enforced.

## `sources/bpf-next/arch/parisc/math-emu/math-emu.h`
- Purpose: tiny public interface for the parisc math-emulation trap handler.
- Key symbols/deps: includes `<asm/ptrace.h>` and declares `extern int handle_fpe(struct pt_regs *regs);`.
- Integration/risks/study notes: this is the bridge from trap code into the emulation subsystem; there is no implementation detail here, only the exported entrypoint contract.

## `sources/bpf-next/arch/parisc/math-emu/sfadd.c`
- Purpose: implements single-precision floating-point addition with full IEEE-style exceptional-case handling, denormal support, normalization, rounding, and trap/flag generation.
- Key symbols/deps: exports `sgl_fadd`; depends on `float.h` and `sgl_float.h`; core helpers include `Sgl_right_align`, `Sgl_subtract_withextension`, `Ext_*` rounding bits, normalization macros, and status register helpers.
- Integration/risks/study notes: `fpudispatch.c` uses this for `FADD` and parts of multi-op emulation; the code is structured around sign/magnitude compare, zero/denormal fast paths, then add-vs-subtract magnitude flows, with a dense normalization/underflow tail; study the `save` XOR sign test and `round:`/`underflow:` labels together, because they encode most subtle behavior.

## `sources/bpf-next/arch/parisc/math-emu/sfcmp.c`
- Purpose: implements single-precision compare and writes the result through the FP status C-bit/condition machinery.
- Key symbols/deps: exports `sgl_fcmp`; depends on `float.h` and `sgl_float.h`; uses condition helpers from `float.h` (`Equal`, `Lessthan`, `Greaterthan`, `Unordered`, `Exception`) and `Set_status_cbit`.
- Integration/risks/study notes: `fpudispatch.c` wraps this with `update_status_cbit()` to emulate PA83/PA89/PA2.0 compare queues; NaN handling is split between signaling-invalid behavior and unordered compares, while signed-zero equality is handled explicitly, so this file is small but architecturally important.

## `sources/bpf-next/arch/parisc/math-emu/sfdiv.c`
- Purpose: implements single-precision floating-point division using software normalization, non-restoring division, rounding, overflow/underflow classification, and exception signaling.
- Key symbols/deps: exports `sgl_fdiv`; depends on `float.h` and `sgl_float.h`; uses `guardbit`, `stickybit`, `Sgl_denormalize`, `Sgl_setoverflow`, and the trap/flag helpers for invalid, divide-by-zero, overflow, underflow, and inexact.
- Integration/risks/study notes: dispatched for `FDIV`; the core quotient loop subtracts/adds the divisor against a shifted remainder, then converts leftover remainder into guard/sticky state for rounding; the underflow path is intricate because it precomputes whether the rounded result is “tiny,” so that part deserves close review when debugging edge cases.

## `sources/bpf-next/arch/parisc/math-emu/sfmpy.c`
- Purpose: implements single-precision floating-point multiply with NaN/Inf/zero handling, denormal normalization, shift-add mantissa multiplication, and final rounding/exceptions.
- Key symbols/deps: exports `sgl_fmpy`; depends on `float.h` and `sgl_float.h`; notable helpers are `Sgl_leftshiftby4`, `Sbit28..31`, `Sgl_setoverflow`, `Sgl_denormalize`, and status-register macros.
- Integration/risks/study notes: used both directly for `FMPY` and indirectly inside multi-op/fused op code; the mantissa product is accumulated four bits at a time with explicit guard/sticky tracking, which is simpler than hardware FMAs but easy to regress if refactored.

## `sources/bpf-next/arch/parisc/math-emu/sfrem.c`
- Purpose: implements single-precision IEEE remainder-like behavior by repeated subtraction/normalization rather than division plus multiply-back.
- Key symbols/deps: exports `sgl_frem`; depends on `float.h` and `sgl_float.h`; key state is `opnd1_exponent`, `opnd2_exponent`, `stepcount`, and `roundup`, with invalid/underflow handling via the status macros.
- Integration/risks/study notes: dispatched for `FREM`; after normalizing operands it iteratively reduces the dividend, then chooses the nearest integer multiple and possibly flips the sign for halfway/greater-than-half cases; this routine is exact except for underflow denormalization, so its corner cases are mostly semantic rather than rounding-noise issues.

## `sources/bpf-next/arch/parisc/math-emu/sfsqrt.c`
- Purpose: computes single-precision square root in software, including NaN/Inf/negative checks and inexact rounding.
- Key symbols/deps: exports `sgl_fsqrt`; depends on `float.h` and `sgl_float.h`; uses a bit-by-bit root construction loop over `newbit`/`sum`, plus rounding-mode checks and `Set_inexactflag`.
- Integration/risks/study notes: dispatched for `FSQRT`; the algorithm is compact but lightly documented, with comments explicitly saying explanation is missing, so this is a file where re-deriving the root-construction method from the loop is worthwhile before modifying it.

## `sources/bpf-next/arch/parisc/math-emu/sfsub.c`
- Purpose: implements single-precision subtraction; structurally mirrors `sfadd.c` but flips infinity/sign and add/sub magnitude decisions for subtraction semantics.
- Key symbols/deps: exports `sgl_fsub`; depends on `float.h` and `sgl_float.h`; uses the same extension-based alignment/rounding helpers as addition, with different sign handling (`Sgl_invert_sign`, `save >= 0` branch meaning magnitude subtraction).
- Integration/risks/study notes: dispatched for `FSUB` and used in multi-op subtraction paths; because it parallels `sfadd.c` closely, it is a good candidate for paired study, and also carries the same maintenance risks around duplicated normalization and underflow logic.

## `sources/bpf-next/arch/parisc/math-emu/sgl_float.h`
- Purpose: macro library implementing single-precision data access, classification, normalization, rounding, overflow/underflow shaping, and the “single-extended” 2-word format used by fused multiply-add code.
- Key symbols/deps: wraps `float.h`/`hppa.h` primitives into `Sgl_*` operations and `Sglext_*` extended helpers; defines pointer copy macros, NaN/infinity constructors, `Sgl_normalize`, `Sgl_denormalize`, `Sgl_setoverflow`, and many shift/add/subtract helpers.
- Integration/risks/study notes: nearly every single-precision source file depends on this header, so it is effectively the implementation substrate rather than just declarations; heavy macro indirection and mutating lvalue parameters make call-site reasoning hard, and `Sglext_denormalize`’s use of `DBL_P` stands out as something worth verifying during deeper review.

## `sources/bpf-next/arch/parisc/mm/Makefile`
- Purpose: build manifest for `arch/parisc/mm`.
- Key symbols/deps: always builds `init.o fault.o ioremap.o fixmap.o`; conditionally adds `hugetlbpage.o` under `CONFIG_HUGETLB_PAGE`.
- Integration/risks/study notes: this is the only visible build/config source in the MM subset; it shows `fault.c` and `fixmap.c` are always part of parisc MM, while hugepage support is optional.

## `sources/bpf-next/arch/parisc/mm/fault.c`
- Purpose: handles parisc page faults, exception-table fixups, fault classification by instruction type, signal delivery, and a special non-access DTLB fault path for probe/cache instructions.
- Key symbols/deps: major functions are `parisc_acctyp`, `fixup_exception`, `trap_name`, `do_page_fault`, and `handle_nadtlb_fault`; depends on Linux MM, extable, perf, and trap infrastructure plus parisc register layout in `struct pt_regs`.
- Integration/risks/study notes: this is the architecture page-fault core, bridging raw trap codes and Linux `handle_mm_fault()`/signal behavior; notable details are instruction decoding to infer `VM_READ`/`VM_WRITE`/`VM_EXEC`, encoded extable fixups that also stuff `-EFAULT` into a GPR, and careful user-vs-kernel fault separation; the goto-heavy flow and mixed lock ownership around retry/error paths are the main study points.

## `sources/bpf-next/arch/parisc/mm/fixmap.c`
- Purpose: provides parisc implementations of fixed virtual mapping setup and teardown.
- Key symbols/deps: exports `set_fixmap()` and `clear_fixmap()`; depends on page-table walkers (`pgd_offset_k`, `p4d_offset`, `pud_offset`, `pmd_offset`, `pte_offset_kernel`), `PAGE_KERNEL_RWX`, `virt_to_kpte`, and `flush_tlb_kernel_range`.
- Integration/risks/study notes: this is low-level MM plumbing used by kernel fixed-address mappings; it writes PTEs directly and always flushes the kernel TLB for the affected page, so permission choice (`PAGE_KERNEL_RWX`) and synchronization assumptions matter.

## `sources/bpf-next/arch/parisc/mm/hugetlbpage.c`
- Purpose: implements parisc hugepage PTE allocation, lookup, installation, clearing, write-protect, and access-flag updates.
- Key symbols/deps: exports `huge_pte_alloc`, `huge_pte_offset`, `set_huge_pte_at`, `huge_ptep_get_and_clear`, `huge_ptep_set_wrprotect`, and `huge_ptep_set_access_flags`; internally uses `purge_tlb_entries_huge()` and `__set_huge_pte_at()`.
- Integration/risks/study notes: optional via `CONFIG_HUGETLB_PAGE`; the implementation maps a Linux hugepage as a run of normal PTEs and bumps `pte_val(entry)` by `PAGE_SIZE` across the range, then purges each hardware huge-TLB chunk; the main architectural assumption is `REAL_HPAGE_SHIFT <= HPAGE_SHIFT`, enforced with `BUILD_BUG_ON()`.
