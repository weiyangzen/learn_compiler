# Research: sources/gcc/gcc/config/arc/builtins.def

## Purpose
`builtins.def` is the declarative inventory of ARC machine builtins. It tells the ARC backend which user-visible `__builtin_arc_*` functions exist, how many arguments they take, what tree prototype they use, which insn or expander they map to, which CPU features gate them, and which function attributes they should carry.

## Important APIs/data structures
- The file is consumed through a caller-provided macro of the form `DEF_BUILTIN(NAME, N_ARGS, TYPE, ICODE, MASK, ATTRS)`.
- Entries cover control/system operations such as `NOP`, `RTIE`, `SYNC`, `BRK`, `SWI`, `CLRI`, `SLEEP`, `SR`, and `SETI`.
- Scalar instruction builtins include `NORM`, `NORMW`, `SWAP`, `DIVAW`, `CORE_READ`, `LR`, `FFS`, and `FLS`.
- A large middle block enumerates ARC SIMD builtins, bracketed by `SIMD_BEGIN` and `SIMD_END`, with many vector arithmetic, logic, shuffle, load/store, and run-control forms.
- Later entries define ARCv2 DSP and multiply-accumulate builtins such as `QMACH`, `DMPYH`, `DMACWH`, `VMAC2H`, and combined add/sub SIMD operations.
- The `MASK` column is not just a bitmask constant; it contains target predicates like `TARGET_V2`, `TARGET_NORM`, `TARGET_SIMD_SET`, and `TARGET_PLUS_QMACW`.

## Control flow
- During builtin registration, the including source expands each `DEF_BUILTIN` row into internal builtin descriptors and user-visible declaration nodes.
- During expansion, the backend either maps directly to the listed insn/exapnder name or falls back to hand-written expansion logic when `ICODE` is `nothing` or `N_ARGS` is `-1`.
- The target predicate in the `MASK` field is checked to decide whether a builtin is available for the selected ARC CPU/features.

## Dependencies
- Depends on the inclusion site defining `DEF_BUILTIN` and the various function-type nodes like `void_ftype_void`, `v8hi_ftype_v8hi_v8hi`, and `long_ftype_v4hi_v4hi`.
- Coupled to ARC machine-description patterns and expanders through `ICODE` names such as `clrsbsi2`, `rotlsi2_cnt16`, `vaddaw_insn`, `qmach`, and `addsubv4hi3`.
- Depends on ARC feature macros from `arc.h` and associated backend state such as `TARGET_SIMD_SET` and `TARGET_PLUS_DMPY`.

## Integration points
- Serves as the shared source of truth between ARC builtin declaration setup and ARC builtin expansion logic.
- The SIMD marker entries suggest that some consuming code treats the SIMD region specially rather than as a flat list.
- Because user-facing names are formed from `NAME`, changes here propagate to both compiler builtins and front-end diagnostics.

## Risks
- Declarative tables like this can drift from actual insn support if an `ICODE` name or predicate changes elsewhere.
- The SIMD region is large and repetitive, so copy-paste mistakes in type signatures, arity, or feature gates are plausible.
- Using `nothing` for some entries means the correctness of those builtins depends on matching custom expansion code outside this file.

## Test/build signals
- Build-time signals include successful inclusion by the ARC builtin-registration source and successful resolution of referenced function-type nodes and insn codes.
- Target tests should cover declaration availability, rejection on unsupported CPUs, and correct code generation for representative scalar, system, SIMD, and DSP builtins.
