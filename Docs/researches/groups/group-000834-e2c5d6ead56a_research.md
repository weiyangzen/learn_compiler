## `sources/bpf-next/arch/powerpc/lib/qspinlock.c`
PowerPC qspinlock slowpath with an MCS-style per-CPU queue plus paravirtual heuristics for stealing, yielding, and “sleepy” contention tracking. Key symbols are `struct qnode/qnodes`, `queued_spin_lock_slowpath()`, `try_to_steal_lock()`, `queued_spin_lock_mcs_queue()`, and the inline asm helpers that manipulate lock word bits (`_Q_LOCKED_VAL`, `_Q_MUST_Q_VAL`, `_Q_SLEEPY_VAL`, tail encoding). Dependencies are arch qspinlock/paravirt interfaces, per-CPU state, topology/NUMA, scheduler clock, and debugfs tuning knobs; integration role is the architecture-specific contended lock path exported to the kernel. Main risks are memory-ordering bugs, stale qnode reuse, PV heuristics changing fairness/latency, and debugfs runtime retuning around `maybe_stealers` relying on `synchronize_rcu()`.

## `sources/bpf-next/arch/powerpc/lib/quad.S`
Tiny assembly helpers for 128-bit load/store and reservation variants used by instruction emulation. Exports `do_lq`, `do_stq`, `do_lqarx`, and `do_stqcx`, each wrapped with `EX_TABLE` fixups to return `-EFAULT` instead of taking a fault. Integration is through `sstep.c`; study the register ABI carefully because results/CR state are returned through fixed registers and memory pointers.

## `sources/bpf-next/arch/powerpc/lib/restart_table.c`
Linear search over linker-defined restart/soft-mask tables. `search_kernel_soft_mask_table()` returns a boolean for an address range match; `search_kernel_restart_table()` returns the matched fixup PC; both are marked `NOKPROBE_SYMBOL`. Dependencies are the `__start/__stop` section symbols and kprobes exclusion; risk is only O(n) lookup cost and total reliance on correct table population elsewhere.

## `sources/bpf-next/arch/powerpc/lib/rheap.c`
“Remote heap” allocator that tracks ranges in metadata separate from managed memory, suitable for uncached/foreign-endian regions. Important pieces are `rh_info_t` free/taken/empty lists, dynamic growth via `grow()/assure_empty()`, coalescing in `attach_free_block()`, and allocation APIs (`rh_alloc*`, `rh_free`, `rh_attach_region`, `rh_detach_region`). It depends on list APIs, slab allocation, and `asm/rheap.h`; integration role is a generic region allocator with optional early-boot static backing. Risks: no internal locking, many linear scans, slot exhaustion handled weakly, and pointer fixup during growth invalidates cached block pointers.

## `sources/bpf-next/arch/powerpc/lib/sstep.c`
Large instruction-analysis and single-step emulation engine for PowerPC, covering integer ops, branches, loads/stores, cache ops, FP/VMX/VSX access, prefixed ISA 3.1 instructions, and special cases like `dcbz`. Core symbols are `analyse_instr()`, `emulate_update_regs()`, `emulate_loadstore()`, and `emulate_step()`, supported by address/effective-address helpers, byte-reversal helpers, and the `quad.S` hooks. Dependencies span `pt_regs`, user access helpers, CPU feature tables, FP/VMX/VSX register shims, and text-patching ABI details; this is central to ptrace/kprobes/debug stepping correctness. Main risks are decode drift versus ISA evolution, endian/alignment corner cases, kernel-vs-user state handling for FP/VMX/VSX, and subtle correctness bugs in prefixed instruction forms and condition-code/XER updates.

## `sources/bpf-next/arch/powerpc/lib/string.S`
Simple assembly implementations of `strncpy`, `strncmp`, and `memchr`. They use count-register loops and are exported as generic arch string helpers. Risks are low; study notes are mostly calling convention and condition-register use.

## `sources/bpf-next/arch/powerpc/lib/string_32.S`
32-bit `__arch_clear_user()` optimized with `dcbz` on cacheline-aligned spans and exception-table fixups for fault accounting. It depends on cacheline constants from `<asm/cache.h>` and returns the number of uncleared bytes on fault. Integration is the low-level user-zeroing primitive; risks are correctness around partial faults and the assumption that the target is cacheable for the `dcbz` fast path.

## `sources/bpf-next/arch/powerpc/lib/string_64.S`
64-bit `__arch_clear_user()` with short/medium/long zeroing paths, alignment prologue, `dcbz` for large cacheline-aligned ranges, and fixup labels/macros (`err1/2/3`) that preserve remaining byte counts. It depends on cache geometry from `ppc64_caches` and the PPC64 ABI linkage macros. Risks center on fault-recovery accounting and alignment-sensitive control flow rather than algorithmic complexity.

## `sources/bpf-next/arch/powerpc/lib/strlen_32.S`
Optimized PPC32 `strlen()` using word-at-a-time zero-byte detection (`lomagic/himagic`) and a separate misaligned entry path. Purpose is fast string scanning with no external dependencies beyond PPC asm/cache headers. Risk is mostly maintainability: the bit tricks are compact but easy to misread.

## `sources/bpf-next/arch/powerpc/lib/test-code-patching.c`
Late-init self-tests for branch encoding/decoding and runtime patching primitives. Exercises `create_branch`, `create_cond_branch`, `translate_branch`, `patch_instruction`, `patch_instructions`, `patch_uint`, and `patch_ulong`, including prefixed 64-bit instructions and cross-page patch ranges. Dependencies are `asm/text-patching.h`, vmalloc/vzalloc, and helper branch classifiers; integration role is regression coverage for ABI-sensitive text patching. Risks are low but it only checks representative cases, not concurrent/live patch behavior.

## `sources/bpf-next/arch/powerpc/lib/test_emulate_step.c`
Instruction-emulation self-tests for `emulate_step()` covering load/store, FP, Altivec, VSX, prefixed loads/stores, and many compute instructions compared against real execution. Key structures/macros are `compute_test`, prefixed instruction builders (`TEST_PLD`, `TEST_PADDI`, etc.), `run_tests_load_store()`, `run_tests_compute()`, and the ignore/negative-test flags. Dependencies are CPU feature checks, `asm/sstep.h`, text patching, and the helper executor in `test_emulate_step_exec_instr.S`; main value is differential validation of `analyse_instr()/emulate_update_regs()`. Risk: test quality depends on hardware feature availability and only covers enumerated corner cases.

## `sources/bpf-next/arch/powerpc/lib/test_emulate_step_exec_instr.S`
Assembly harness that patches a placeholder NOP site, loads a synthetic `pt_regs` state into real registers, executes one instruction, and writes the resulting architectural state back. Important symbols are `exec_instr` and the `patch__exec_instr` patch site. It integrates directly with `test_emulate_step.c`; risks are ABI fragility and limited scope to instructions that can safely run in this harness.

## `sources/bpf-next/arch/powerpc/lib/vmx-helper.c`
Helpers for temporarily enabling kernel Altivec/VMX in copy and memcpy-like paths. `enter_vmx_usercopy()/exit_vmx_usercopy()` add pagefault suppression and preemption control; `enter_vmx_ops()/exit_vmx_ops()` are a lighter pair for MMU-off or memcpy-style users. Dependencies are scheduler/preemption state, `enable_kernel_altivec()`, and interrupt-context checks; risk is mostly context-loss or reschedule hazards, which the code mitigates with `pagefault_disable()` and deferred resched via `set_dec(1)`.

## `sources/bpf-next/arch/powerpc/math-emu/Makefile`
Build wiring for PowerPC software FP emulation. `math-emu-common-objs` are shared by “HW unimplemented” and full emulation modes; `CONFIG_SPE` adds `math_efp.o`; `CFLAGS_*` disable builtin `fabs` and selectively relax or re-enable missing-prototype warnings. Integration role is feature-to-object mapping; study notes are the split between trap-on-unimplemented hardware assistance and full software emulation.

## `sources/bpf-next/arch/powerpc/math-emu/fabs.c`
Implements FP absolute value by clearing the sign bit in the high 32-bit word of a PPC double register image. No soft-fp machinery; direct bit manipulation only. Risk is negligible and reflects PPC register layout assumptions.

## `sources/bpf-next/arch/powerpc/math-emu/fadd.c`
Double-precision add emulator using soft-fp macros: unpack `frA/frB`, `FP_ADD_D`, then `__FP_PACK_D`. Returns `FP_CUR_EXCEPTIONS` for FPSCR handling by the caller. Dependency is fully on `soft-fp`/`double.h`; study note: this is the template most arithmetic ops follow.

## `sources/bpf-next/arch/powerpc/math-emu/fadds.c`
Single-precision-result add implemented by doing the operation in double precision and packing with `__FP_PACK_DS`. Purpose is emulating `fadds` semantics while preserving exception flow. Same dependency/risk profile as `fadd.c`.

## `sources/bpf-next/arch/powerpc/math-emu/fcmpo.c`
Ordered FP compare that updates both FPSCR condition bits and a caller-supplied CR field. It explicitly raises `EFLAG_VXVC` on NaNs, uses `FP_CMP_D`, maps comparison results through `code[]`, and writes both `__FPU_FPSCR` and `*ccr`. Integration role is condition-code side-effect emulation; risk is in the exact CR/FPSCR bit mapping.

## `sources/bpf-next/arch/powerpc/math-emu/fcmpu.c`
Unordered FP compare, similar to `fcmpo` but without forcing `VXVC` on NaN. It updates FPSCR compare-result bits and the selected CR field, returning `0`. Study note: compare it directly with `fcmpo.c` to see ordered-vs-unordered exception behavior.

## `sources/bpf-next/arch/powerpc/math-emu/fctiw.c`
Converts double to 32-bit integer word using current rounding mode via `FP_TO_INT_D`, then stores the result in `frD[1]`. Very small wrapper around soft-fp conversion macros. Risk is entirely delegated to soft-fp semantics and caller-side FPSCR handling.

## `sources/bpf-next/arch/powerpc/math-emu/fctiwz.c`
Same conversion as `fctiw`, but temporarily forces `FP_RND_ZERO` in `__FPU_FPSCR` and restores the prior FPSCR afterward. Important symbol is the save/restore of `fpscr`. Risk: localized FPSCR mutation must stay paired.

## `sources/bpf-next/arch/powerpc/math-emu/fdiv.c`
Double-precision divide with explicit PowerPC exception setup before `FP_DIV_D`: zero/zero raises `VXZDZ`, inf/inf raises `VXIDI`, nonzero divided by zero raises `DIVZERO` and may early-return if traps are enabled. Integration is standard arithmetic emulation plus PPC-specific invalid-operation bookkeeping. Study note: this file shows how soft-fp results are combined with architecture-visible trap policy.

## `sources/bpf-next/arch/powerpc/math-emu/fdivs.c`
Single-result version of `fdiv`, identical control flow but packing through `__FP_PACK_DS`. Dependencies and risks mirror `fdiv.c`. Good reference for how the tree differentiates “precision of operation” from “precision of final register image.”

## `sources/bpf-next/arch/powerpc/math-emu/fmadd.c`
Double fused multiply-add style emulation implemented as `T = A * C`, then `R = T + B`, with explicit invalid-operation checks for inf*0 (`VXIMZ`) and inf plus opposite-signed inf (`VXISI`). It uses soft-fp multiply/add primitives rather than a single fused primitive. Risk: if exact ISA requires true fused semantics, correctness depends on what the soft-fp macros guarantee here.

## `sources/bpf-next/arch/powerpc/math-emu/fmadds.c`
Single-result counterpart to `fmadd`, packing with `__FP_PACK_DS`. Same exception checks and same semantic caveat about whether the operation is truly fused versus decomposed. Study alongside `fmadd.c`.

## `sources/bpf-next/arch/powerpc/math-emu/fmr.c`
Implements FP move by copying the two 32-bit words of the source register image. No exception behavior or soft-fp dependency. Pure register-image manipulation.

## `sources/bpf-next/arch/powerpc/math-emu/fmsub.c`
Multiply-subtract implemented by computing `A*C`, negating `B`’s sign if not NaN, then adding. It preserves NaN sign behavior by skipping the sign flip for NaNs and raises `VXIMZ`/`VXISI` like related fused ops. Risk is again semantic fidelity to hardware fused behavior.

## `sources/bpf-next/arch/powerpc/math-emu/fmsubs.c`
Single-result version of `fmsub`, identical logic with `__FP_PACK_DS`. Dependencies and caveats match `fmsub.c`. Useful comparison point for packed-result differences only.

## `sources/bpf-next/arch/powerpc/math-emu/fmul.c`
Double multiply with inf*0 invalid-operation detection (`VXIMZ`), then `FP_MUL_D` and `__FP_PACK_D`. Purpose is straightforward arithmetic emulation with debug prints under `DEBUG`. Low structural risk beyond soft-fp correctness.

## `sources/bpf-next/arch/powerpc/math-emu/fmuls.c`
Single-result version of `fmul`. Same exception detection, same double-domain internal operation, final pack to single precision. No extra integration logic.

## `sources/bpf-next/arch/powerpc/math-emu/fnabs.c`
Negative absolute value: sets the sign bit in the high word and copies the low word. Pure bitwise transformation of the PPC double image. No dependencies beyond the register layout.

## `sources/bpf-next/arch/powerpc/math-emu/fneg.c`
FP negate implemented as sign-bit toggle on the high word. Extremely small helper used by the main decoder. No risk beyond word-order assumptions.

## `sources/bpf-next/arch/powerpc/math-emu/fnmadd.c`
Negative multiply-add: same `A*C + B` flow as `fmadd`, then flips the result sign if the result class is not NaN. Exception handling mirrors `fmadd`. Study note: sign inversion is post-addition, not operand rewriting.

## `sources/bpf-next/arch/powerpc/math-emu/fnmadds.c`
Single-result version of `fnmadd` using `__FP_PACK_DS`. Behavior and caveats match the double-result form. No unique dependencies.

## `sources/bpf-next/arch/powerpc/math-emu/fnmsub.c`
Negative multiply-subtract: computes `A*C + (-B)` and then negates the non-NaN result sign. Combines the sign handling patterns from `fmsub` and `fnmadd`. Risk is mostly semantic subtlety around NaNs and exact fused behavior.

## `sources/bpf-next/arch/powerpc/math-emu/fnmsubs.c`
Single-result counterpart to `fnmsub`. Same exception/sign rules, single-precision packing. Best read as the final member of the multiply-add/sub family.

## `sources/bpf-next/arch/powerpc/math-emu/fre.c`
Stub for reciprocal estimate that currently returns `-ENOSYS`. It is still wired into the decoder table, so caller behavior must tolerate unimplemented emulation. Main risk is feature gaps on systems expecting software fallback.

## `sources/bpf-next/arch/powerpc/math-emu/fres.c`
Stub for single-precision reciprocal estimate; also returns `-ENOSYS`. Same integration risk as `fre.c`. No soft-fp logic here.

## `sources/bpf-next/arch/powerpc/math-emu/frsp.c`
Round-to-single-precision emulation by unpacking a double and repacking with `__FP_PACK_DS`. Purpose is format conversion plus exception propagation. Very small but important because many FP paths rely on correct narrowing semantics.

## `sources/bpf-next/arch/powerpc/math-emu/frsqrte.c`
Stub for reciprocal square-root estimate returning success (`0`) without doing work. That makes it semantically riskier than the `-ENOSYS` stubs because silent no-op behavior may mask missing emulation. Needs careful verification against actual call paths.

## `sources/bpf-next/arch/powerpc/math-emu/frsqrtes.c`
Single-precision reciprocal square-root estimate stub, also returning `0` without visible computation. Same silent-success risk as `frsqrte.c`. This is a file worth flagging for completeness review.

## `sources/bpf-next/arch/powerpc/math-emu/fsel.c`
Implements `fsel` by unpacking only operand A and choosing between raw register images `frB` and `frC`: NaN or negative nonzero A selects B, otherwise C. No arithmetic on B/C, so payloads are preserved bitwise. Risk is entirely in matching PowerPC’s exact NaN/negative-zero selection semantics.

## `sources/bpf-next/arch/powerpc/math-emu/fsqrt.c`
Double square-root with explicit invalid exceptions for negative nonzero inputs (`VXSQRT`) and NaNs (`VXSNAN`), then `FP_SQRT_D` and pack. Dependency is `soft-fp` sqrt support. Study note: negative zero is intentionally allowed through because the guard excludes `FP_CLS_ZERO`.

## `sources/bpf-next/arch/powerpc/math-emu/fsqrts.c`
Single-result version of `fsqrt`, same prechecks and same computation, packed via `__FP_PACK_DS`. No unique integration behavior. Mirrors `fsqrt.c` closely.

## `sources/bpf-next/arch/powerpc/math-emu/fsub.c`
Double subtraction implemented by flipping B’s sign when not NaN, checking inf-opposite-sign invalidity (`VXISI`), then using `FP_ADD_D`. Purpose is arithmetic emulation with explicit PPC invalid-operation semantics. Risk profile is the same as other decomposed arithmetic ops.

## `sources/bpf-next/arch/powerpc/math-emu/fsubs.c`
Single-result version of `fsub`, with `__FP_PACK_DS`. Same logic and exception behavior as `fsub.c`. Good paired study target with `fadds.c`.

## `sources/bpf-next/arch/powerpc/math-emu/lfd.c`
Loads an 8-byte double image from user memory into an emulated FP register image using `copy_from_user`. This is a pure data-movement helper used by `math.c`. Risk is only fault propagation.

## `sources/bpf-next/arch/powerpc/math-emu/lfs.c`
Loads a 32-bit float from user memory, unpacks it as single, converts to double format with `FP_CONV`, then stores into the emulated FP register image; NaNs get special raw packing to preserve expected representation. Dependencies are `single.h`, `double.h`, and user-copy helpers. The NaN-special-case is the main study point.

## `sources/bpf-next/arch/powerpc/math-emu/math.c`
Primary PowerPC FP-unavailable emulator: decodes trapped instructions, maps them to helper functions, marshals operands from `current->thread.TS_FPR`, records exceptions into FPSCR via `record_exception()`, optionally updates CR1, and advances `nip` or reports trap/illegal status. Important symbols are the opcode tables/macros, `record_exception()`, and `do_mathemu()`. Dependencies include soft-fp state, thread FP save area, user instruction fetch, and many helper files in this directory; integration role is the architecture’s central software-FP dispatcher. Risks are decoder coverage gaps, exact FPSCR/CR side-effect accuracy, and reliance on stubs for some operations.

## `sources/bpf-next/arch/powerpc/math-emu/math_efp.c`
SPE/e500 floating-point emulation and rounding-fixup path. `do_spe_mathemu()` decodes SPE instructions, unpacks scalar/vector single or double values from `evr`/GPR state, performs soft-fp operations, updates `SPEFSCR` and CR fields, and handles software exception mode; `speround_handler()` patches up round-to-±inf cases; `spe_mathemu_init()` detects the e500 a005 erratum. Dependencies are heavy: SPE register ABI, `soft-fp`, per-thread `evr`/`spefscr_last`, `PR_FP_EXC_*`, and PVR detection. Risks are high because this is ISA- and CPU-erratum-sensitive, with many opcode-specific semantic branches and manual exception-bit reconciliation.

## `sources/bpf-next/arch/powerpc/math-emu/mcrfs.c`
Moves an FPSCR field into a CR field and clears the source field bits in FPSCR, with special handling for field 0. This is control-register state manipulation, not arithmetic. Main risk is exact bitfield mapping.

## `sources/bpf-next/arch/powerpc/math-emu/mffs.c`
Copies the current FPSCR into `frD[1]`. Very small helper used by the main emulator. No notable risks.

## `sources/bpf-next/arch/powerpc/math-emu/mtfsb0.c`
Clears a single FPSCR bit unless it is one of the architecturally protected bits 1 or 2. Purpose is direct FPSCR control emulation. Risk is low and confined to bit-number interpretation.

## `sources/bpf-next/arch/powerpc/math-emu/mtfsb1.c`
Sets a single FPSCR bit, again excluding bits 1 and 2. Structurally identical to `mtfsb0.c`. No extra dependencies.

## `sources/bpf-next/arch/powerpc/math-emu/mtfsf.c`
Implements masked FPSCR field transfer from an FP register image. It computes the field mask from `FM`, applies it while suppressing derived bits (`FPSCR_VX`, `FPSCR_FEX`, `0x800`), then recomputes aggregate invalid/exception-enable state. Important because it centralizes FPSCR consistency rules. Risk is in bit-mask correctness and matching ISA-defined derived-bit behavior.

## `sources/bpf-next/arch/powerpc/math-emu/mtfsfi.c`
Writes a 4-bit immediate into one FPSCR field, using a reduced mask for field 0. Simple control-register update helper. No arithmetic dependencies.

## `sources/bpf-next/arch/powerpc/math-emu/stfd.c`
Stores an emulated FP register image to user memory as an 8-byte double via `copy_to_user`. It intentionally does almost nothing else. Risk is limited to user-copy failure.

## `sources/bpf-next/arch/powerpc/math-emu/stfiwx.c`
Stores only the low 32-bit integer word (`frS[1]`) of an FP register image to user memory. Purpose is emulating `stfiwx`. Very small helper with straightforward fault semantics.

## `sources/bpf-next/arch/powerpc/math-emu/stfs.c`
Converts an emulated double register image to single precision, packs it, and stores to user memory unless an enabled trap should prevent the store. Important symbols are `FP_CONV`, `_FP_PACK_CANONICAL`, `_FP_PACK_RAW_1_P`, and `__FPU_TRAP_P()`. Risk is subtle: store suppression depends on exception/trap state, so side effects must match hardware ordering.

## `sources/bpf-next/arch/powerpc/math-emu/udivmodti4.c`
128-bit unsigned divide/mod helper adapted from libgcc-style soft-fp support. `_fp_udivmodti4()` computes quotient/remainder pairs using normalization, `udiv_qrnnd`, and multiword subtract/multiply macros. Integration role is backend arithmetic support for emulation/runtime helpers; main study note is that behavior depends on `_FP_W_TYPE` configuration and normalization macros from `soft-fp.h`.

## `sources/bpf-next/arch/powerpc/mm/Makefile`
Top-level PowerPC MM build map. It selects common MM objects, optional subdirectories for nohash/book3s32/book3s64/KASAN/PTDUMP, and feature objects like NUMA, hugetlb, noncoherent DMA, and coprocessor fault handling. Integration role is purely configuration/build composition.

## `sources/bpf-next/arch/powerpc/mm/book3s32/Makefile`
Book3S/32 MM sub-build rules. It disables KASAN sanitization for `mmu.o`, conditionally adds `-DDISABLE_BRANCH_PROFILING`, always builds `mmu.o` and `mmu_context.o`, and selects low-level MMU backends (`nohash_low.o`, `hash_low.o`, `tlb.o`, `kuap.o`) based on config. Study note: this file shows where per-platform MMU implementation splits occur.
