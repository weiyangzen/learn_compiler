# Research: sources/gcc/gcc/config/rs6000/rs6000-internal.h

## Purpose
This header is the internal cross-file contract for the RS/6000 backend. It centralizes shared type definitions, global declarations, small inline helpers, and function prototypes that tie together the RS/6000 source files implementing prologues/epilogues, calling conventions, builtin handling, machine-state setup, and target-specific object emission.

## Important APIs and data structures
The key data structure is `rs6000_stack_t`, which describes the computed stack-frame layout. It records save/restore requirements, ABI, per-register-class save offsets, parameter and local-area sizes, exception-handling slots, alignment padding, and total frame size. Prologue/epilogue code and other backend logic rely on this struct as the summarized stack plan.

Other notable declarations include:
- target-global state such as `need_toc_init`, `toc_label_name`, `rs6000_pic_labelno`, and `rs6000_machine`,
- the `ALTIVEC_REG_BIT` macro for VRSAVE bit-mask encoding,
- the inline `quad_address_offset_p` helper for validating d-form quad-address offsets,
- Mach-O `branch_island` declarations guarded by `TARGET_MACHO`,
- a large set of prototypes for functions implemented in `rs6000-logue.cc`, `rs6000-call.cc`, and related RS/6000 backend files,
- global ABI-tracking booleans `rs6000_passes_float`, `rs6000_passes_long_double`, `rs6000_passes_vector`, `rs6000_returns_struct`, and `cpu_builtin_p`.

## Control flow
The header contains almost no runtime logic. The only executable content is the inline `quad_address_offset_p`, which checks signed 16-bit range plus 16-byte alignment for quad-memory d-form instructions.

Its real control role is architectural: it defines which functions and globals may be shared between translation units. For example, call-lowering code in `rs6000-call.cc` exports its ABI hooks here, while prologue/epilogue code exports stack and entry helpers that other RS/6000 files can call through this header.

## Dependencies
This header depends on `rs6000-builtins.h` for generated builtin enums and structs. That makes it part of the bridge between handwritten backend code and generated builtin metadata.

It also depends on many GCC core types being visible before inclusion, including `tree`, `rtx`, `machine_mode`, `HOST_WIDE_INT`, `sbitmap`, `basic_block`, and `bitmap`. Consumers must include the usual GCC backend headers first.

The Mach-O section depends on `vec<>` and garbage-collected vector support being available when `TARGET_MACHO` is enabled.

## Integration points
This file is the main private header shared across the RS/6000 backend implementation. Any source file that needs stack-layout details, call hook declarations, builtin interfaces, or target-global state will include it.

The generated builtin machinery integrates through this header because call/builtin code can refer to `rs6000_gen_builtins` and related declarations without directly including the generator output everywhere.

It also serves as the common declaration surface that prevents circular knowledge between `rs6000-call.cc`, `rs6000-logue.cc`, `rs6000.cc`, and OS-specific target files.

## Risks
Because this is a shared internal contract, stale declarations are the main risk. Signature drift between a declaration here and the implementation in another file can produce compile failures or subtler ABI mismatches when attributes or types change.

`rs6000_stack_t` is especially sensitive. Many files may read or write its fields, so reordering, resizing, or redefining semantics of individual fields can ripple broadly through stack generation and unwind-sensitive code.

The header also exposes global booleans used for ABI/object-attribute reporting. Those globals are easy to misuse because they appear cheap and shared, but they encode compiler-state facts that must stay synchronized with call analysis elsewhere.

## Test/build signals
The first signal is broad: because many RS/6000 sources include this header, any incompatible change usually causes a wide compile break.

Behavioral validation is indirect:
- prologue/epilogue tests exercise `rs6000_stack_t` consumers,
- ABI and builtin tests exercise function declarations exposed here,
- Mach-O/Darwin tests exercise conditional declarations such as branch islands,
- generated-builtin rebuilds confirm that the `rs6000-builtins.h` dependency remains compatible.
