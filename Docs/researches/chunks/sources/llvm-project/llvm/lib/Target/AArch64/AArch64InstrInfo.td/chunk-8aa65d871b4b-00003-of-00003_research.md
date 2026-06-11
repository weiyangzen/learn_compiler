## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td`

This chunk is a late, pattern-heavy portion of AArch64 TableGen instruction selection. It maps LLVM DAG/custom AArch64 nodes and intrinsics to concrete AArch64/AdvSIMD instructions, pseudos, aliases, and feature-gated architecture-extension encodings.

Purpose:
- Defines selection patterns for scalar/vector shifts, traps, bitcasts, vector extracts/inserts, pairwise reductions, dot products, nontemporal stores, tail calls, LS64, MOPS, pointer authentication, newer Arm architectural extensions, FP8 operations, checked pointer arithmetic, compare-and-branch, LSFE atomics, and final included AArch64 sub-instruction files.
- Much of the code is not instruction definitions from scratch, but `Pat`, `PatFrag`, `OutPatFrag`, `multiclass`, and feature-gated `defm` glue connecting legalized IR/DAG forms to existing instruction classes.

Important symbols and configuration:
- Trap lowering:
  - `(trap)` -> `BRK 1`
  - `(debugtrap)` -> `BRK 0xF000`
  - `ubsan_trap_xform`, `gi_ubsan_trap_xform`, `ubsan_trap_imm` encode UBSan trap kinds by OR-ing the trap kind with `'U' << 8`.
- Vector multiply/high and saturating multiply:
  - `mulhs`/`mulhu` for `v16i8`, `v8i16`, `v4i32` use `SMULL`/`UMULL`, `SMULL2`/`UMULL2`, then `UZP2`.
  - `AArch64sqdmulh` maps to `SQDMULH*`.
- Bitcast handling is extensive and endian-sensitive:
  - Little-endian mostly uses direct register-class copies or identity casts.
  - Big-endian inserts `REV16`, `REV32`, `REV64`, and sometimes `EXTv16i8` to preserve lane ordering.
  - The large comment explains why LD1/ST1 lane byte-swapping makes bitcasts non-free on BE.
- Pairwise operations:
  - `PairwiseUZPBinOp` and `PairwiseZIPBinOp` recognize `uzp/zip` shuffle forms feeding add/min/max/fadd and replace them with `ADDP`, `FADDP`, `UMAXP`, `UMINP`, `SMAXP`, `SMINP`, `FMAXP`, `FMINP`.
  - Some special patterns prefer `ADDP Rn, Rn` and extract low subregisters.
- Nontemporal stores:
  - Feature predicates: `[IsLE, NotForCodeSize]`.
  - Uses `STNP*` because there is no single-input non-temporal store.
  - Patterns are coordinated with `LowerNTStore` and `isLegalNTStore` in `AArch64ISelLowering.cpp`.
- Tail-call pseudos:
  - `TCRETURNdi`, `TCRETURNri`, `TCRETURNriALL`, `TCRETURNrix16x17`, `TCRETURNrix17`, `TCRETURNrinotx16`.
  - Selection depends on `TailCallAny`, `TailCallX16X17`, `TailCallX17`, and `TailCallNotX16`.
- Dot-product recognition:
  - `dot_v4i8`, `dot_v8i8`, `dot_v16i8` detect scalarized multiply-add reductions and select `SDOT`/`UDOT`.
  - Requires `HasDotProd`.
- LS64 support:
  - Custom DAG nodes `LS64_BUILD` and `LS64_EXTRACT`.
  - `LD64B`, `ST64B`, `ST64BV`, `ST64BV0` under `HasLS64`.
  - Uses `GPR64x8Class` and subregister indices `x8sub_0` through `x8sub_7`.
- MOPS support:
  - Real instructions: `CPYFP`, `CPYFM`, `CPYFE`, `CPYP`, `CPYM`, `CPYE`, `SETP`, `SETM`, `SETE`.
  - Tagging variants require `HasMOPS` plus `HasMTE`.
  - Pseudos model three-instruction sequences with `Size = 12`, NZCV effects, memory effects, and tied outputs.
- New architecture-extension blocks:
  - `HasCLRBHB`: `clrbhb` alias for `HINT 22`.
  - `HasCSSC`: scalar `ABS`, `CNT`, `CTZ`, `SMAX`, `SMIN`, `UMAX`, `UMIN`.
  - `RPRFM`: range prefetch with explicit encoding and fallback decoder namespace.
  - `HasLSE128`: 128-bit atomic pair operations like `SWPP`, `LDCLRP`, `LDSETP`.
  - `HasRCPC3`: `STILP`, `LDIAPP`, `STLR`, `LDAPR`, plus NEON `STLUR`, `LDAPUR`, `STL1`, `LDAP1`.
  - `SYSPxt`, `SYSPxt_XZR`, `MRRS`, `MSRR` cover 128-bit system instructions/registers.
  - `HasFP8`, `HasFP8FMA`, `HasFP8DOT2`, `HasFP8DOT4`: FP8 conversions, scaling, FMA, dot product.
  - `HasFAMINMAX`: maps `fmin/fmax(abs(a), abs(b))` forms to `FAMIN`/`FAMAX`.
  - `HasCPA`: checked pointer arithmetic `ADDPT`, `SUBPT`, `MADDPT`, `MSUBPT`.
  - `HasCMPBR`: compare-and-branch register/immediate instructions, aliases, and codegen pseudos.
  - `HasLSFE`: floating-point and BF16 atomic load/store operations.

Dependencies:
- Relies on many symbols defined elsewhere in the AArch64 TableGen hierarchy: register classes (`GPR64`, `FPR128`, `V128`, etc.), subregisters (`dsub`, `ssub`, `sub_32`), predicates (`HasMOPS`, `IsBE`, `HasFP8`, etc.), instruction multiclasses, intrinsic names, custom DAG nodes, and operand classes.
- Explicitly includes at the end:
  - `AArch64InstrAtomics.td`
  - `AArch64SVEInstrInfo.td`
  - `AArch64SMEInstrInfo.td`
  - `AArch64InstrGISel.td`

Integration role:
- This file is central to generating LLVM’s AArch64 instruction selector, assembler/disassembler metadata, aliases, pseudos, and feature-conditional instruction availability.
- The visible chunk bridges high-level LLVM DAG operations and AArch64-specific operations into actual machine instructions or pseudos consumed by later lowering/expansion passes.
- Pseudos such as tail calls, MOPS operations, Swift async context storage, and compare-branch forms are placeholders for later AArch64 backend expansion or emission logic.

Risks:
- Big-endian bitcast patterns are fragile: incorrect `REV`/`EXT` choice can silently reorder lanes and miscompile vector memory traffic.
- Pattern priority matters. Several patterns use `AddedComplexity`; changing complexity can cause less-specific patterns to win.
- Feature predicates are correctness-critical. Missing predicates could expose instructions for unsupported CPUs; overly strict predicates could block legal codegen.
- Pseudo metadata such as `mayLoad`, `mayStore`, `Defs`, `Uses`, `Size`, tied operands, and early-clobber annotations affects scheduling, register allocation, and verifier behavior.
- Some areas explicitly note limitations or FIXME items: nontemporal store lowering is little-endian only, `v1f64` load/store promotion is questioned, and vector-by-element/SVE dot-product patterns are missing.

Study notes:
- Read the big-endian bitcast section together with AArch64 load/store lowering to understand LLVM’s lane-ordering model.
- For a new instruction pattern, check whether an existing multiclass already captures the encoding shape and whether a feature predicate is required.
- For pseudos, study the later expansion pass before changing operands or side-effect flags.
- For scalarized-vector idiom recognition, dot-product and pairwise-add patterns are good examples of matching larger DAG shapes into single target instructions.
