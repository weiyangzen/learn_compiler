# Research: sources/gcc/gcc/config/rs6000/rs6000-logue.cc

## Purpose
`rs6000-logue.cc` is the RS/6000 and PowerPC backend's prologue/epilogue implementation file. It computes per-function stack layout, decides which registers must be preserved, selects save/restore strategies, emits RTL for frame setup and teardown, and prints ABI-specific assembly fragments such as ELFv2 global-entry-point setup and AIX traceback tables. The file is also responsible for target-specific unwind metadata shape, stack probing, split-stack support, and several ABI corner cases involving TOC, CR fields, and link register handling.

## Important APIs and Data Structures
- `rs6000_init_machine_status()` initializes `machine_function` state and clears the cached `stack_info.reload_completed` bit.
- `rs6000_stack_info()` is the central stack-layout constructor. It fills the file-global `static rs6000_stack_t stack_info` cache with register-save decisions, offsets, sizes, ABI selection, and strategy flags.
- `save_reg_p()`, `first_reg_to_save()`, `first_fp_reg_to_save()`, `first_altivec_reg_to_save()`, and `compute_vrsave_mask()` translate dataflow liveness and ABI rules into concrete save requirements.
- `rs6000_savres_strategy()` encodes the save/restore plan in bitflags such as `SAVE_INLINE_GPRS`, `SAVE_MULTIPLE`, `REST_INLINE_FPRS`, and `REST_NOINLINE_FPRS_DOESNT_RESTORE_LR`.
- `rs6000_emit_prologue()` and `rs6000_emit_epilogue()` are the main RTL emitters. They orchestrate stack adjustment, LR/CR/TOC saves, vector saves, out-of-line helpers, shrink-wrap integration, ROP hash support, and EH-specific logic.
- `rs6000_output_function_prologue()` and `rs6000_output_function_epilogue()` emit textual assembly directives that cannot be represented only as RTL, notably ELFv2 local-entry metadata and AIX traceback tables.
- Helper builders such as `rs6000_emit_allocate_stack_1()`, `rs6000_emit_allocate_stack()`, `rs6000_frame_related()`, `gen_frame_store()`, `gen_frame_load()`, and `rs6000_emit_savres_rtx()` manufacture frame memory accesses and annotate them for DWARF CFA generation.
- `frame_pointer_needed_indeed` refines the generic `frame_pointer_needed` decision to the hard-frame-pointer cases that this file actually has to materialize.
- `rs6000_pic_labelno`, `savres_routine_syms`, and `morestack_ref` cache assembler labels and helper symbol references across functions.

## Control Flow
- Stack planning starts in `rs6000_stack_info()`. It caches by `reload_completed`, collects live GP/FP/AltiVec registers, computes special save requirements for PIC/TOC, EH return data, VRSAVE, ROP hash slots, and ABI-specific save offsets, then derives `push_p`, `lr_save_p`, and `savres_strategy`.
- The save/restore strategy phase branches heavily on ABI (`ABI_AIX`, `ABI_ELFv2`, `ABI_V4`, `ABI_DARWIN`), optimization mode, shrink-wrap settings, fixed registers, and whether out-of-line helper routines are legal for the current register set.
- Prologue expansion in `rs6000_emit_prologue()` proceeds in ordered stages: optional stack-check probing, Darwin `save_world` fast path, early V.4 or EH stack allocation, LR capture, optional ROP hash store, CR capture, FP/GP/vector saves, EH-return save slots, AIX TOC-save fixup, late stack allocation for non-V.4 ABIs, frame-pointer setup, VRSAVE handling, PIC/TOC setup, and split-stack argument-pointer setup.
- Epilogue expansion in `rs6000_emit_epilogue()` mirrors the same state in reverse, but has additional branching for sibling-call epilogues, EH-return epilogues, backchain-based SP restoration, red-zone-sensitive restore ordering, and exit-via-helper-routine cases.
- Separate shrink-wrap hooks (`rs6000_get_separate_components()`, `rs6000_components_for_bb()`, `rs6000_emit_prologue_components()`, `rs6000_emit_epilogue_components()`, `rs6000_set_handled_components()`) expose register-save work as independently placeable components to the generic shrink-wrapping machinery.
- Assembly output functions run after RTL emission. `rs6000_output_function_prologue()` prints extern declarations for save/restore helpers, emits ELFv2 global-entry-point and `.localentry` sequences, and inserts profiling hooks. `rs6000_output_function_epilogue()` handles Mach-O branch islands, AIX/ELFv2 traceback tables, and deferred TOC section initialization.
- Split-stack support is handled by `rs6000_expand_split_stack_prologue()`, `rs6000_live_on_entry()`, and `rs6000_split_stack_space_check()`, which inject a `__morestack` call path and tell dataflow about live hard registers introduced by that path.

## Dependencies
- The file is tightly coupled to GCC backend internals through `rtl.h`, `backend.h`, `df.h`, `expr.h`, `output.h`, `tree-pass.h`, `target.h`, and `except.h`.
- It depends on RS/6000 target-private definitions from `rs6000-internal.h`, including `rs6000_stack_t`, ABI constants, register numbers, TOC/Altivec helpers, and machine-function fields.
- It calls into generic target hooks and global compiler state such as `targetm.binds_local_p`, `current_function_decl`, `cfun`, `crtl`, dataflow bitmaps, and DWARF-related note builders.
- The implementation assumes specific MD patterns and helper symbols exist, for example `gen_movdi_update_stack`, `gen_probe_stack_rangedi`, `gen_prologue_movesi_from_cr`, `gen_hashst`, `gen_hashchk`, `gen_load_toc_*`, `gen_split_stack_return`, and external save/restore helper names synthesized by `rs6000_savres_routine_name()`.

## Integration Points
- This file sits on the boundary between generic GCC frame lowering and the RS/6000 machine description. Generic code asks it for return addresses, sibcall legality, shrink-wrap components, and split-stack liveness, while MD-generated instruction patterns consume the RTL it emits.
- Unwind integration is explicit: most save/restore emitters add `RTX_FRAME_RELATED_P`, `REG_FRAME_RELATED_EXPR`, `REG_CFA_OFFSET`, `REG_CFA_RESTORE`, and `REG_CFA_DEF_CFA` annotations so DWARF frame info matches the exact prologue/epilogue sequence.
- ABI integration is pervasive. AIX, ELFv2, Darwin, and V.4 each get different frame layouts, TOC rules, CR-save conventions, traceback behavior, helper-routine naming, and red-zone assumptions.
- Exception unwinding and `__builtin_eh_return` integration alter both frame layout and restore logic by adding EH data-register spill slots and, under ELFv2, separate CR-field spill slots for independent unwinder restoration.
- Security and runtime integration points include stack-clash probing, stack-limit checks, optional ROP hash store/check instructions, and split-stack calls into `__morestack`.

## Risks
- The file relies on many cross-cutting invariants between RTL notes, ABI layout, helper-routine semantics, and scheduler behavior. Incorrect frame-related notes can silently break unwinding or shrink-wrap correctness.
- `stack_info` is a mutable file-global cache keyed only by current-function context and `reload_completed`, so misuse outside the expected function-lifecycle ordering would produce stale layout data.
- Large-frame and helper-routine paths are especially fragile because they combine synthetic frame pointers, backchain loads, register-clobber constraints, and ABI-specific helper pointer registers.
- CR save/restore handling is delicate. The code explicitly works around the mismatch between CR fields and DWARF register modeling; scheduler movement between `mfcr`/store or load/`mtcr` would corrupt unwind semantics if the surrounding uses/notes are wrong.
- Several features disable or constrain optimizations due to known issues, such as turning off shrink-wrap when ROP hash slots are active. That suggests unresolved interactions between the generic optimizer and this backend code path.
- Split-stack support hardcodes use of `r29`, `r12`, and `__morestack`; any ABI or register-allocation assumption drift here can create hard-register conflicts.

## Test and Build Signals
- There are no self-contained tests in this file, but its behavior is observable through generated prologue/epilogue assembly, DWARF CFA notes, traceback tables, and helper-symbol references.
- Debugging hooks such as `TARGET_DEBUG_STACK` and `debug_stack_info()` provide a built-in signal for verifying stack-layout decisions during backend development.
- Build-time assertions (`gcc_assert`, `gcc_checking_assert`, `gcc_unreachable`) enforce many invariants, especially around Darwin `save_world`, helper-register usage, save ranges, and ABI-specific offset expectations.
- Successful validation for changes here would normally require at least target-specific compile tests that inspect emitted assembly for AIX, ELFv2, V.4, Darwin, split-stack, stack-clash-protection, EH-return, and shrink-wrap scenarios, because most failures are code-generation regressions rather than front-end-visible compile errors.
