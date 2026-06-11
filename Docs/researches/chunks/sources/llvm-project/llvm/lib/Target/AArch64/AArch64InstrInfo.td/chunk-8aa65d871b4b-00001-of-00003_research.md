## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td`

This chunk is the opening and large central portion of LLVM’s TableGen instruction description for AArch64. It defines subtarget predicates, SelectionDAG node types, pattern fragments, instruction aliases, pseudos, and many concrete instruction families used by the AArch64 backend for code generation, assembly parsing/disassembly, and instruction selection.

**Purpose and integration role**

- Establishes feature gates such as `HasV8_0a`, `HasSVE`, `HasSME`, `HasPAuth`, `HasMTE`, `HasLSUI`, `HasGCS`, etc., mapping C++ `AArch64Subtarget` queries to assembler predicates.
- Defines AArch64-specific `SDNode`s such as `AArch64call`, `AArch64brcond`, `AArch64csel`, `AArch64adrp`, `AArch64LOADgot`, `AArch64tlsdesc_callseq`, `AArch64stg`, `AArch64ldp`, and many vector/crypto/arithmetic nodes.
- Provides instruction-selection patterns from LLVM IR / SelectionDAG operations and intrinsics to AArch64 instructions.
- Includes format definition files:
  - `AArch64InstrFormats.td`
  - `SVEInstrFormats.td`
  - `SMEInstrFormats.td`
- Defines many pseudos expanded later by backend code, including call stack adjustment, stack probing, jump-table dispatch, pointer-authentication sequences, TLS descriptor calls, HWASAN checks, KCFI checks, and MTE tagging loops.

**Important symbols and configuration**

- `AssemblerPredicateWithAll` wraps feature predicates with `FeatureAll` support.
- Streaming-mode-sensitive predicates are prominent:
  - `HasSME`
  - `HasSME2`
  - `HasSVE_or_SME`
  - `HasNonStreamingSVE_or_SME2`
  - `HasNEONandIsStreamingSafe`
- Function-level predicates under `let RecomputePerFunction = 1` include:
  - `ForCodeSize`
  - `UseSTRQro`
  - `TailCallX16X17`, `TailCallX17`, `TailCallNotX16`, `TailCallAny`
  - `SLSBLRMitigation`
  - `OptimizedGISelOrOtherSelector`
- ABI/security-relevant pseudos and instructions include:
  - `PAUTH_PROLOGUE`, `PAUTH_EPILOGUE`
  - `BLRA`, `BRA`, `AUTx16x17`, `AUTxMxN`, `PAC`, `AUTPAC`
  - `AUTH_TCRETURN`, `AUTH_TCRETURN_BTI`
  - `BR_JumpTable`
  - `KCFI_CHECK`
  - `HWASAN_CHECK_MEMACCESS*`
  - `TLSDESC_CALLSEQ`, `TLSDESC_AUTH_CALLSEQ`
- Memory and endian-sensitive patterns distinguish little-endian vector `LDR/STR` use from big-endian cases, often guarded by `IsLE`.

**Dependencies visible in the chunk**

- Relies on TableGen classes/multiclasses from included format files, for example `AddSub`, `LoadUI`, `StoreUI`, `BranchReg`, `SystemNoOperands`, `SIMDThreeSameVectorDot`, `CompareAndSwap`, and many others.
- Relies on feature definitions such as `FeatureSVE`, `FeatureSME`, `FeaturePAuth`, `FeatureMTE`, etc., which are referenced but not defined in this chunk.
- Relies on C++ backend hooks through predicate strings and pattern predicates, including `AArch64Subtarget`, `AArch64FunctionInfo`, `CurDAG`, `MaskedLoadSDNode`, `MaskedStoreSDNode`, and `MaskedGatherScatterSDNode`.

**Risks and sharp edges**

- Feature predicates must stay synchronized with subtarget methods and architectural availability. A mismatch can accept illegal assembly, reject valid assembly, or select instructions for unsupported CPUs.
- Streaming SVE/SME predicates are subtle; some instructions are legal in streaming mode only under specific feature combinations.
- Pointer authentication and BTI tail-call register constraints encode ABI/security assumptions around `x16`, `x17`, `LR`, and `SP`; mistakes here could affect control-flow integrity.
- Endianness-specific vector load/store patterns intentionally avoid some direct `LDR/STR` selections on big-endian targets.
- Many pseudos declare `Size`, `Defs`, `Uses`, side effects, and duplicability constraints. These values matter for scheduling, branch relaxation, unwind/security sequences, and late expansion.
- Several aliases intentionally parse newer mnemonic forms even without the feature, but only emit them when feature predicates are enabled; this is compatibility-sensitive.

**Study notes**

- Read this file as the backend’s declarative contract between LLVM IR/DAG nodes, AArch64 machine instructions, assembler syntax, and subtarget feature gating.
- The early sections define vocabulary: predicates, `SDTypeProfile`s, `SDNode`s, and `PatFrag`s.
- The later sections define concrete instruction families: system instructions, move immediates, arithmetic, logical ops, branches, loads/stores, atomics, MTE, pointer authentication, and crypto/vector extensions.
- For any instruction-selection issue, trace from the `Pat` or intrinsic pattern to the concrete instruction/multiclass, then check the surrounding `Predicates`, `Defs/Uses`, and pseudo-expansion comments.
