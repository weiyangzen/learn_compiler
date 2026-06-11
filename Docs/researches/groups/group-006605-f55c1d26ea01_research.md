## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixIrreducibleControlFlow.cpp`
- Purpose: `MachineFunctionPass` that rewrites irreducible CFGs in WebAssembly machine IR into single-entry loops without linearizing general control flow. It operates recursively on single-entry regions, computes SCCs, and inserts dispatch/routing blocks only where needed.
- Important symbols:
  - `ReachabilityGraph` models region-local reachability, ignoring exits and branches back to the region entry. It tags SCC membership and collects loop entries per SCC.
  - `processRegion` is the main recursive driver: repeatedly fixes multi-entry SCCs, then recurses into loop SCCs once the current region is reducible.
  - `makeSingleEntryLoop` creates a `BR_TABLE_I32` dispatch block, a helper virtual register, per-entry routing blocks, and rewrites predecessor terminators/successors.
  - `addImplicitDefs` patches dominance/liveness fallout after CFG rewrites by inserting `IMPLICIT_DEF` for virtually all live vregs and moving `ARGUMENT_*` defs to the top of the entry block.
- Dependencies/integration:
  - Uses `MachineBasicBlock`, `MachineFunctionPass`, `MachineInstrBuilder`, `WebAssemblySubtarget`, and target opcodes such as `BR_TABLE_I32`, `CONST_I32`, `BR`, `IMPLICIT_DEF`.
  - Registered as `"wasm-fix-irreducible-control-flow"` and exposed via `createWebAssemblyFixIrreducibleControlFlow()`.
- Risks:
  - `addImplicitDefs` is intentionally heavy-handed and may weaken analyses or hide more precise liveness issues.
  - CFG rewriting depends on careful successor/terminator remapping and layout-predecessor heuristics; mistakes here would silently corrupt machine CFG structure.
  - SCC processing assumes region single-entry structure; debug assertions guard that only in `NDEBUG` builds.
- Study notes:
  - The pass chooses code size/minimal intervention over duplication.
  - Dispatch defaults are faked by reusing the last target because `br_table` requires one.
  - Determinism is enforced by sorting entries by `MachineBasicBlock` number before rewriting.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFrameLowering.cpp`
- Purpose: implements WebAssembly frame/prologue/epilogue lowering, including stack-pointer globalization via `__stack_pointer`, frame/base pointer policy, red-zone use, EH-related SP preservation, and promotion of some allocas into wasm locals.
- Important symbols:
  - `getLocalForStackObject` lazily converts eligible frame objects in wasm var address spaces into `TargetStackID::WasmLocal`, recording local index in object offset and local count in object size.
  - `hasBP`, `hasFPImpl`, `hasReservedCallFrame`, `needsSPForLocalFrame`, `needsPrologForEH`, `needsSP`, `needsSPWriteback` define frame strategy from `MachineFrameInfo`, explicit SP uses, EH mode, red-zone eligibility, and alignment requirements.
  - `emitPrologue` loads `__stack_pointer`, optionally materializes base/frame pointers, subtracts stack size, aligns SP, and conditionally writes SP back to the global.
  - `emitEpilogue` reconstructs final SP from BP/FP/SP plus stack size and writes it back when required.
  - `writeSPToGlobal` centralizes emission of `GLOBAL_SET_{I32,I64} __stack_pointer`.
- Dependencies/integration:
  - Interacts with `WebAssemblyFunctionInfo` for params/locals/base-pointer vreg tracking, `WebAssemblySubtarget` for 32/64-bit opcode selection, and `MachineFrameInfo`/`MachineRegisterInfo`.
  - Uses external symbol `__stack_pointer` as the user stack abstraction instead of a hardware SP.
- Risks:
  - Frame-object metadata is overloaded: stack object offset/size store wasm-local bookkeeping, so any consumer assuming normal meanings must respect `WasmLocal` stack IDs.
  - EH/SP writeback logic is policy-heavy and easy to regress when changing red-zone or frame-address behavior.
  - Comments note missing CFI emission and wasm64 TODOs.
- Study notes:
  - WebAssembly has no callee-saved-register save/restore here.
  - FP points to bottom of fixed-size locals, not a saved prior FP, enabling positive offsets.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFrameLowering.h`
- Purpose: declares the WebAssembly-specific `TargetFrameLowering` implementation and the public helpers other lowering/isel code uses.
- Important symbols/configuration:
  - `RedZoneSize = 128` is the ABI policy constant for leaf-stack red-zone use.
  - Public API includes `emitPrologue`, `emitEpilogue`, `eliminateCallFramePseudoInstr`, `hasReservedCallFrame`, `isSupportedStackID`, `getDwarfFrameBase`, `needsPrologForEH`, `writeSPToGlobal`, and static helpers like `getLocalForStackObject`, `getSPReg`, `getFPReg`, and opcode selectors.
  - Constructor fixes stack growth down, 16-byte stack/transient alignment, and marks stack realignment supported.
- Dependencies/integration:
  - Included by instruction selection/lowering code that needs frame-object hoisting or target SP/FP/opcode lookup.
- Risks:
  - Header exposes several policy helpers as part of the backend contract; changes here ripple into DAG lowering and later passes.
- Study notes:
  - Private helpers split “needs local SP”, “needs SP writeback”, and “has BP”, which explains the branching in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyGISel.td`
- Purpose: thin GlobalISel TableGen entry point for WebAssembly.
- Important symbols/configuration:
  - Includes `WebAssembly.td` and `WebAssemblyCombine.td`; no target-specific matchers or instructions are defined directly in this file.
- Dependencies/integration:
  - Serves as the aggregation point for GlobalISel-relevant patterns and complex operand matcher definitions generated from included TableGen sources.
- Risks:
  - Minimal file; meaningful behavior lives in included `.td` files, so this file alone is mostly wiring.
- Study notes:
  - Useful as a breadcrumb that GlobalISel support is intended, but this subset does not expose the actual patterns.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelDAGToDAG.cpp`
- Purpose: SelectionDAG-to-MachineInstr selector for WebAssembly. It handles pre-isel frame-object hoisting, custom intrinsic/atomic/call selection, address folding, and emits target-specific machine nodes before falling back to generated pattern matching.
- Important symbols:
  - `WebAssemblyDAGToDAGISel` extends `SelectionDAGISel`; `PreprocessISelDAG` hoists unused wasm-local stack objects via `WebAssemblyFrameLowering::getLocalForStackObject`.
  - `Select` custom-lowers:
    - `ISD::ATOMIC_FENCE` to `COMPILER_FENCE` or `ATOMIC_FENCE` with wasm memory order encoding.
    - wasm TLS intrinsics to `GLOBAL_GET`.
    - `wasm_ref_test_func` into `TABLE_GET_FUNCREF` + `REF_TEST_FUNCREF` with encoded function signature.
    - EH intrinsics (`wasm_catch`, `wasm_throw`, `wasm_rethrow`).
    - `WebAssemblyISD::{CALL,RET_CALL}` into split `CALL_PARAMS`/`CALL_RESULTS` machine nodes.
  - Address selection helpers (`SelectAddrOperands*`, `SelectAtomicAddrOperands*`) fold constants, target globals, some `OR`/`ADD` forms, and attach atomic order immediates.
  - `encodeFunctionSignature` packs wasm func type metadata into a large `APInt` placeholder for later MC lowering.
- Dependencies/integration:
  - Depends on generated matcher code `WebAssemblyGenDAGISel.inc`, `WebAssemblyFrameLowering`, `WebAssemblyUtilities`, wasm binary format enums, EH info, and target symbols/tables.
  - Forms the bridge from legalized DAG nodes to machine pseudos consumed by later custom inserters / MC lowering.
- Risks:
  - Signature packing is intentionally hacky (`xor` to force `CImm` emission); this is fragile and coupled to MC lowering assumptions.
  - Address folding is disabled in PIC for some cases and relies on `NoUnsignedWrap`/known-bits reasoning; incorrect folds would change memory semantics.
  - Call lowering depends on later recombination of split call nodes.
- Study notes:
  - Atomic ordering is collapsed to wasm’s `ACQ_REL` or `SEQ_CST` encoding.
  - `SelectInlineAsmMemoryOperand` only supports simple `"m"` memory operands.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelLowering.cpp`
- Purpose: main WebAssembly `TargetLowering` implementation. It defines legal/custom/expand actions, calling convention lowering, frame/global/TLS/intrinsic lowering, custom inserters, and a substantial set of DAG combines for SIMD, atomics, bulk memory, wide arithmetic, and wasm-specific address spaces.
- Important symbols/configuration:
  - Constructor configures register classes, pointer type behavior, legal/custom actions for loads/stores/globals/TLS/varargs/frame indices/calls/vectors/atomics/bulk-memory-adjacent ops, and target DAG combines.
  - Calling/return lowering:
    - `LowerCall` enforces supported calling conventions, tail-call restrictions, byval/vararg buffer handling, Swift ABI filler args, funcref call table setup, and emits `WebAssemblyISD::CALL`/`RET_CALL`.
    - `LowerFormalArguments` models incoming args as `WebAssemblyISD::ARGUMENT`, populates `WebAssemblyFunctionInfo`, and handles caller-provided vararg buffer pointers.
    - `LowerReturn` emits `WebAssemblyISD::RETURN`.
  - Memory/address-space lowering:
    - `LowerLoad` / `LowerStore` convert wasm var-address-space accesses either to `GLOBAL_GET/SET` or `LOCAL_GET/SET`, using `WebAssemblyFrameLowering::getLocalForStackObject`.
    - `LowerGlobalAddress`, `LowerGlobalTLSAddress`, `LowerExternalSymbol`, `LowerJumpTable`, `LowerBR_JT`, `LowerVASTART`, `LowerFRAMEADDR`, `LowerRETURNADDR` specialize ABI/symbol handling.
  - Custom inserters:
    - `LowerFPToInt`, `LowerMemcpy`, `LowerMemset`, `LowerCallResults` expand pseudos into CFG diamonds/triangles or final call instructions.
  - SIMD/wide-arithmetic helpers:
    - `Replace128Op`, `LowerMUL_LOHI`, `LowerUADDO`, `LowerBUILD_VECTOR`, `LowerVECTOR_SHUFFLE`, `LowerShift`, `LowerEXTEND_VECTOR_INREG`, and many DAG-combine helpers optimize toward wasm SIMD/wide instructions.
- Dependencies/integration:
  - Deeply tied to `WebAssemblySubtarget`, `WebAssemblyMachineFunctionInfo`, wasm intrinsics, target opcodes/nodes, SelectionDAG, MachineFrameInfo, and later MC lowering/custom inserter stages.
  - Central backend policy point: instruction selection, ABI lowering, symbol addressing, and vector canonicalization all funnel through here.
- Risks:
  - This file encodes many proposal-gated feature interactions (`SIMD128`, `FP16`, `RelaxedSIMD`, `WideArithmetic`, `ReferenceTypes`, `BulkMemory`, `TailCall`, `ExceptionHandling`); regressions can be highly feature-specific.
  - Several transforms create/reshape CFG during custom insertion; PHI/successor correctness is critical.
  - Many combines depend on precise vector shapes and legalization phase ordering; comments explicitly call out infinite-loop and type-legalizer crash hazards.
  - Some functionality intentionally hard-fails (`computed gotos`, `clear_cache`, unsupported calling-convention features).
- Study notes:
  - Wasm-specific address spaces are first-class: globals and promotable allocas bypass linear memory entirely.
  - Bulk memory pseudos are lowered to safe CFGs to preserve C `memcpy`/`memset` semantics around zero-length out-of-bounds cases.
  - Funcref indirect calls are implemented via a special table slot and then cleared to avoid hidden GC roots.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelLowering.h`
- Purpose: declaration surface for `WebAssemblyTargetLowering`.
- Important symbols/configuration:
  - Exposes overrides for type/legalization policy, ABI lowering, intrinsic handling, custom inserters, known-bits reasoning, vector preferences, DAG combines, and all custom lowerers (`Lower*` methods).
  - Keeps `const WebAssemblySubtarget *Subtarget` as private backend state.
  - Declares `WebAssembly::createFastISel(...)`.
- Dependencies/integration:
  - This header defines the contract implemented by `WebAssemblyISelLowering.cpp` and consumed by the target machine / SelectionDAG pipeline.
- Risks:
  - Large private surface means backend behavior is spread across many custom hooks; interface drift between declaration and implementation would be painful.
- Study notes:
  - Good map file: the method list reflects the backend’s main specialization areas even without reading implementation details.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrAtomics.td`
- Purpose: TableGen definitions for atomic instructions and selection patterns: wait/notify, fences, atomic loads/stores, binary RMWs, and cmpxchg-style ternary RMWs for both 32-bit and 64-bit addressing modes.
- Important symbols/configuration:
  - `AtomicAddrOps32` / `AtomicAddrOps64` are `ComplexPattern`s backed by `SelectAtomicAddrOperands32/64`, producing `{offset, addr, order}`-style operands.
  - `ATOMIC_I` and `ATOMIC_NRI` multiclasses factor common encoding/opcode-prefix logic (`0xfe00 | lowbyte`) and `HasAtomics` gating.
  - Defines full opcode families:
    - `MEMORY_ATOMIC_NOTIFY_*`, `MEMORY_ATOMIC_WAIT*_*`
    - `COMPILER_FENCE`, `ATOMIC_FENCE`
    - `ATOMIC_LOAD*`, `ATOMIC_STORE*`
    - `ATOMIC_RMW_*` for add/sub/and/or/xor/xchg/cmpxchg with subword `_U_` variants
  - Pattern fragments encode legalized DAG shapes for zero-/sign-extension and truncation cases, especially where LLVM legalizer rewrites 64-bit subword atomics into `trunc`, `zext`, `anyext`, `assertzext`, etc.
- Dependencies/integration:
  - Consumes SelectionDAG atomic nodes/pattern fragments and relies on C++ selector helpers for address+order extraction.
  - Feature-gated by `HasAtomics`, plus address-width predicates `HasAddr32` / `HasAddr64`.
- Risks:
  - Pattern coverage is subtle because atomic legalizer output differs from non-atomic loads/stores; mismatches here can silently miss instruction selection opportunities.
  - Memory order and alignment operands are always explicit, so assembler/disassembler and selector contracts must stay aligned.
- Study notes:
  - Sign-extending atomic loads/RMWs are generally synthesized as zero-extending atomic ops followed by separate sign-extension instructions.
  - `COMPILER_FENCE` is a pseudo with `Defs = [ARGUMENTS]`, used only to block reordering.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrBulkMemory.td`
- Purpose: TableGen support for wasm bulk-memory instructions and for higher-level memcpy/memset pseudos that preserve LLVM/C semantics and are later expanded with custom inserters.
- Important symbols/configuration:
  - `BULK_I` multiclass applies bulk-memory opcode prefixing (`0xfc00 | lowbyte`) and `HasBulkMemoryOpt` gating.
  - Defines bespoke DAG node types:
    - `wasm_memcpy` with chain/load/store effects
    - `wasm_memset` with chain/store effects
  - `BulkMemoryOps` defines raw wasm instructions:
    - `MEMORY_INIT_A{32,64}`
    - `MEMORY_COPY_A{32,64}`
    - `MEMORY_FILL_A{32,64}`
  - `BulkMemOps` defines codegen-only pseudos:
    - `MEMCPY_A{32,64}`
    - `MEMSET_A{32,64}`
    These use `usesCustomInserter = 1` because lowering introduces control flow.
  - `DATA_DROP` models the raw bulk-memory segment drop.
- Dependencies/integration:
  - Raw instructions map directly to wasm bulk-memory opcodes.
  - Pseudos are consumed by `EmitInstrWithCustomInserter` in `WebAssemblyISelLowering.cpp`, which expands them into CFG triangles around `memory.copy` / `memory.fill`.
- Risks:
  - Distinction between raw wasm instruction semantics and C-library-like `memcpy`/`memset` semantics is critical; confusing them would break zero-length/out-of-bounds behavior.
  - Feature gating on `HasBulkMemoryOpt` means callers must not emit these nodes/pseudos without the proposal enabled.
- Study notes:
  - Address-width specialization is explicit (`I32` vs `I64` register class families), mirroring wasm32/wasm64 pointer modes.
