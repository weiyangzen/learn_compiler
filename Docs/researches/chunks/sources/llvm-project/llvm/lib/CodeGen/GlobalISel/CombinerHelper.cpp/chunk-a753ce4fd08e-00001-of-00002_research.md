## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp`

Partial view of LLVM GlobalISel’s `CombinerHelper` implementation. This file provides many low-level match/apply helpers used by GlobalISel combiners to rewrite `MachineInstr` generic opcodes into simpler, more legal, or more target-profitable MachineIR forms.

**Purpose and Integration Role**

`CombinerHelper` sits between combiner rules and MachineIR mutation. It owns access to `MachineIRBuilder`, `MachineRegisterInfo`, `GISelChangeObserver`, optional `GISelValueTracking`, optional `MachineDominatorTree`, `LegalizerInfo`, `TargetInstrInfo`, `RegisterBankInfo`, and `TargetRegisterInfo`. Most functions are split into:

- `match...`: recognize a MachineIR pattern and collect match data.
- `apply...`: mutate/replace/erase instructions.
- `try...`: convenience wrapper for match plus apply.

It integrates heavily with GlobalISel legalization and target hooks. Many combines are gated by `isPreLegalize()`, `LegalizerInfo`, `TargetLowering`, memory legality, addressing-mode legality, or register-bank constraints.

**Important Configuration**

- `ForceLegalIndexing`: hidden command-line option forcing indexed load/store legality for testing.
- `PostIndexUseThreshold`: hidden command-line option limiting how many base-pointer uses are scanned for post-indexed addressing combines.
- `DEBUG_TYPE` is `gi-combiner`.

**Core Utility Symbols**

- `CombinerHelper::CombinerHelper(...)`: wires builder, MRI, observer, value tracking, dominator tree, legality info, target info, register-bank info, and register info.
- `getTargetLowering()`, `getMachineFunction()`, `getDataLayout()`, `getContext()`: common accessors.
- `isLegal*()` helpers: central legality predicates for generic opcodes, constants, widening, fewer-elements actions, and pre-legalizer allowance.
- `replaceRegWith`, `replaceRegOpWith`, `replaceOpcodeWith`: observer-aware mutation helpers. These are important because many combines must notify `GISelChangeObserver`.
- `dominates`, `isPredecessor`: local dominance checks, using `MachineDominatorTree` when available and same-block order otherwise.
- `matchEqualDefs`: value-equivalence helper that handles copies, multi-def instructions, invariant loads, physical registers, and `TargetInstrInfo::produceSameValue`.

**Visible Combine Areas**

- Copy and freeze:
  - Removes replaceable `COPY`.
  - Pushes/eliminates `G_FREEZE` only when poison/undef conditions are safe.

- Vector construction/shuffle:
  - Flattens `G_CONCAT_VECTORS` of `G_BUILD_VECTOR` or undef.
  - Converts build-vector of bitcast/unmerge patterns.
  - Converts some shuffles to build-vectors or concat-vectors.
  - Simplifies unmerge/merge, unmerge constants, unmerge undef, dead-lane unmerge to trunc, zext/unmerge patterns.
  - Rebuilds insert-vector-elt chains into `G_BUILD_VECTOR`.
  - Extracts vector elements from build-vectors.
  - Detects full extraction of all build-vector elements and replaces extracts directly.

- Loads/stores and memory:
  - Combines loads followed by extends into extending loads.
  - Folds `load & mask` into `G_ZEXTLOAD`.
  - Folds `G_SEXT_INREG` of loads into `G_SEXTLOAD`.
  - Attempts scalar load from vector load plus extract when simple, legal, fast, and barrier-free.
  - Forms indexed load/store variants with pre/post-index candidates.
  - Combines byte-load OR trees into wider loads, with endian detection and optional `G_BSWAP`.
  - Uses `MachineMemOperand`, `MachinePointerInfo`, volatile/atomic/simple checks, and `TargetLowering::allowsMemoryAccess`.

- Pointer/address arithmetic:
  - Folds chained `G_PTR_ADD` immediates.
  - Reassociates pointer adds while avoiding breaking legal addressing modes.
  - Converts ptr/int round-trips and add of `ptrtoint` into `G_PTR_ADD`.
  - Handles constant `inttoptr` plus pointer offset.
  - Folds null pointer base plus offset into `inttoptr` when address space is integral.

- Integer arithmetic and bitwise:
  - Shift-chain folding, shift-of-shifted-logic, shift-to-unmerge lowering.
  - Mul by power of two to shift.
  - Sub immediate to add negative immediate.
  - Add/sub cancellation patterns.
  - Redundant AND/OR via known bits.
  - URem/SRem/UDiv/SDiv power-of-two and constant divisor lowering using magic multiply sequences.
  - `G_UMULH` by power-of-two to logical shift.
  - Funnel shift recognition, rotate folding, out-of-range rotate modulo.
  - Bitfield extract formation: `G_SBFX`, `G_UBFX` from shifts, masks, and sext-inreg.
  - Saturating truncation recognition from min/max clamps.

- Comparisons/selects/branches:
  - Inverts `G_BRCOND` plus unconditional branch to prefer fallthrough.
  - Folds constant select condition.
  - Pushes NOT through comparison/AND/OR trees using inverse predicates and De Morgan transforms.
  - Simplifies `G_ICMP` using known bits, including true/false replacement.
  - Folds binop into select when select operands and other operand are constants or boolean masks.

- Floating point:
  - Constant-folds unary FP ops including neg, abs, ceil/floor/trunc/round, rint/nearbyint, fpext/fptrunc, sqrt, log2.
  - Folds FP binary ops and FMA when operands are constants.
  - Folds redundant FP neg operands.
  - Converts `fsub -0.0, x` or `+0.0, x` with `nsz` to `fneg(canonicalize x)`.
  - Combines `fadd/fsub` with `fmul` into `G_FMAD` or `G_FMA`, respecting target fusion hooks and fast-math flags.
  - Handles aggressive nested FMA and fpext-fmul forms.
  - Rewrites repeated FP divisions by the same divisor into reciprocal plus multiplies when `FmArcp` and target threshold allow.
  - Handles NaN behavior for `G_FMINNUM/G_FMAXNUM/G_FMINIMUM/G_FMAXIMUM`.

**Dependencies**

Visible includes show dependencies across LLVM ADT, IR constants/patterns, CodeGen MachineIR, GlobalISel helpers, legalization, target lowering, register banks, data layout, APFloat/APInt math, and division-by-constant utilities. Pattern matching relies heavily on `MIPatternMatch`, `GenericMachineInstrs`, `GISelValueTracking`, `LegalizerInfo`, and `TargetLowering`.

**Risks and Correctness Hotspots**

- Observer notifications must surround in-place mutation; missing them can desynchronize combiner/CSE state.
- Many transforms are only valid when legality checks succeed post-legalization.
- Memory combines are sensitive to atomics, volatility, MMO size/type, pointer info, alignment, barriers, and target “fast” memory access answers.
- Dominance fallback without `MDT` is same-block only; cross-block transforms depend on explicit checks.
- Poison/undef and freeze handling is conservative but subtle.
- Register-bank preservation appears in unmerge/merge simplification; post-RegBankSelect combines must avoid invalid banks.
- Address reassociation deliberately avoids breaking legal addressing modes.
- Fast-math/FMA combines depend on flags and target policy; reassociation requires `FmReassoc`.

**Study Notes**

This chunk is best read as a catalog of canonical MachineIR peepholes. The main pattern is: prove legality/profitability, build replacement with `MachineIRBuilder`, then erase or rewrite original instructions with observer-aware helpers. The file is target-sensitive throughout, so combines are not purely algebraic; legality, ABI memory behavior, register banks, and target lowering hooks are part of the semantics. The provided chunk ends mid-function in `matchTruncLshrBuildVectorFold`, so later helpers and file-level closure are not visible here.
