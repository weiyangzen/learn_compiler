## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenDAGPatterns.cpp`
Purpose: main implementation of LLVM TableGen DAG-pattern parsing, type inference, fragment inlining, instruction-pattern decoding, pattern canonicalization, and validation for instruction selection. It builds `CodeGenDAGPatterns` as the central analyzed view of `.td` DAG patterns.

Important symbols/configuration:
- `MachineValueTypeSet`: compact bitset-backed `MVT` set with custom iteration/printing.
- `TypeSetByHwMode`: per-hardware-mode set of possible types, with default-mode propagation, set intersection, validation, and pointer address-space tracking.
- `TypeInfer`: convergence engine for type constraints; key entrypoints are `MergeInTypeInfo`, `Enforce*`, `expandOverloads`, `forceArbitrary`, and `ValidateOnExit`.
- `TreePredicateFn`: interprets PatFrag predicate metadata (`PredicateCode`, `ImmediateCode`, load/store/atomic predicates, memory VT, address spaces, alignment, GISel-specific predicate snippets) and emits predicate code strings.
- `SDTypeConstraint::ApplyTypeConstraint`: applies TableGen SDNode type-profile constraints onto tree nodes.
- `TreePatternNode`: implements cloning, fragment substitution/inlining, implicit type acquisition, type-constraint propagation, structural comparison, match feasibility checks, and printing.
- `TreePattern`: parses DAG/TableGen initializers into trees, computes named nodes, performs repeated type inference, and reports pattern-local errors.
- `CodeGenDAGPatterns`: constructor pipeline is `ParseNodeInfo` -> transforms -> complex patterns -> pattern fragments -> default operands -> instructions -> out frags -> patterns -> variants -> HW mode expansion -> flag inference/verification.

Dependencies/integration role:
- Consumes `Record`, `DagInit`, `ListInit`, `CodeGenInstruction`, `CodeGenTarget`, `CodeGenRegisters`, `SubtargetFeatureInfo`, `CodeGenHwModes`, intrinsic metadata, and SDNode property parsing.
- Produces internal structures used by later TableGen backends to emit matcher tables and to reason about legal types, instruction flags, predicates, and DAG rewrites.
- HW-mode support is integrated deeply: type sets can carry per-mode possibilities, and `ExpandHwModeBasedTypes` explodes patterns into mode-specific variants guarded by subtarget predicate checks.

Risks:
- Type inference is iterative and stateful; contradictions become fatal through `ValidateOnExit`, so subtle backend type-profile mistakes surface late and globally.
- `forceArbitrary` is an intentional fallback for unresolved result types in multi-instruction outputs; it resolves ambiguity pragmatically, not semantically.
- Variant generation (`GenerateVariantsOf`) can multiply pattern count; code deliberately caps associative reassociation to 3 children to control explosion.
- Predicate-code generation is string-based C++ emission; malformed TableGen fields are only caught by explicit validation branches.
- Complex handling around default operands, variadic instructions, suboperands, and fragment alternatives makes operand-order bugs easy to introduce.

Study notes:
- Read this file in layers: type-set machinery -> predicate generation -> `SDTypeConstraint` -> `TreePatternNode` parsing/inference -> `CodeGenDAGPatterns` orchestration.
- `ParseOnePattern` is the key end-to-end flow for a single pattern pair.
- `InferInstructionFlags` and `VerifyInstructionFlags` connect semantic DAG properties back to instruction metadata, which is important for backend correctness.

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenDAGPatterns.h`
Purpose: declarations for the DAG-pattern analysis subsystem implemented in `CodeGenDAGPatterns.cpp`.

Important symbols/configuration:
- `MachineValueTypeSet`: fixed-capacity bitset over `MVT::SimpleTy`; optimized for low-allocation set operations.
- `TypeSetByHwMode`: `InfoByHwMode<MachineValueTypeSet>` wrapper with helpers for “single concrete type”, pointer-typed queries, filtering, and validation.
- `TypeInfer`: public API for all type-merging/enforcement operations plus validation suppression support.
- `SDTypeConstraint`: discriminated union mirroring TableGen `SDTypeConstraint` classes.
- `ScopedName`, `TreePredicateFn`, `TreePredicateCall`: infrastructure for pattern-fragment predicates and captured operand naming scopes.
- `TreePatternNode`: core node representation storing result type sets, result permutation, operator-or-leaf payload, predicates, transform, children, and GISel flags provenance.
- `TreePattern`: parsed pattern wrapper with named-node map, argument list, error state, and inference engine.
- `DAGDefaultOperand`, `DAGInstruction`, `PatternToMatch`, `CodeGenDAGPatterns`: analyzed outputs for default operands, instructions, and final matchable pattern list.

Dependencies/integration role:
- Pulls in `CodeGenIntrinsics`, `SDNodeProperties`, `CodeGenTarget`, LLVM ADT containers, and TableGen `Record`.
- Defines the shared interfaces consumed by multiple TableGen backends, not just one emitter.

Risks:
- `MachineValueTypeSet::Capacity` is fixed at 512 and guarded with asserts; introducing larger `MVT` spaces requires coordinated expansion.
- Many APIs rely on invariants enforced elsewhere (`assert`-heavy), so misuse can fail only in debug builds.
- `TreePatternNode` conflates parsed syntax, inferred typing, predicate metadata, and transform metadata; mutations must preserve all four dimensions.

Study notes:
- The header gives a clean map of subsystem boundaries; use it to orient before diving into the large `.cpp`.
- Pay attention to ownership: most graph structures use `IntrusiveRefCntPtr<TreePatternNode>`, while maps are keyed by `Record *`.

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenHwModes.cpp`
Purpose: implementation of hardware-mode parsing used by instruction-selection/type-resolution code.

Important symbols/configuration:
- `CodeGenHwModes::DefaultModeName = "DefaultMode"`.
- `HwMode`: captures mode name plus predicate list from a `HwMode` record.
- `HwModeSelect`: zips `Modes` and `Objects` lists from a `HwModeSelect` record into `(mode-id, object)` pairs.
- `CodeGenHwModes`: builds mode ID tables and mode-select mappings from the `RecordKeeper`.

Dependencies/integration role:
- Consumed by DAG-pattern code to resolve `ValueTypeByHwMode`, register classes by mode, and HW-mode-specific pattern expansion.
- Uses `Record`/`RecordKeeper`, debug dumping, and TableGen error/assert infrastructure.

Risks:
- Mode IDs are positional (`Modes.size()` at insertion time), so record-collection order matters for stable numbering.
- Hard assertion limits mode count to 32.
- `HwModeSelect` assumes `Modes` and `Objects` are structurally aligned via `zip_equal`; malformed records fail hard.

Study notes:
- This file is intentionally small; its main value is enabling the much richer per-mode logic in DAG/type handling.
- Default mode is represented specially as ID `0` and excluded from the explicit `Modes` vector.

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenHwModes.h`
Purpose: declarations for hardware-mode metadata used across TableGen common code.

Important symbols/configuration:
- `CodeGenHwModes::DefaultMode = 0` and `DefaultModeName`.
- `HwMode`: `Name` plus `Predicates`.
- `HwModeSelect`: vector of `(unsigned modeId, const Record *object)` pairs.
- `CodeGenHwModes`: lookup API for mode IDs, mode names, `HwModeSelect`s, and mode count.

Dependencies/integration role:
- Provides the basic abstraction layer used by `CodeGenDAGPatterns` and any other code that needs to resolve mode-parameterized records.
- Uses `DenseMap` for record-to-ID lookup and `std::map` for select tables.

Risks:
- `getMode()` asserts on `0`; callers must treat default mode separately.
- API exposes raw `Record *` references throughout, so lifetime is tied to the owning `RecordKeeper`.

Study notes:
- Small header, but semantically important: default mode is not just another element; it is a reserved sentinel.
- Read alongside the DAG-pattern type code to understand why many helpers special-case default-mode propagation.

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstAlias.cpp`
Purpose: parses and validates `InstAlias` TableGen records into a structured `CodeGenInstAlias` form that later codegen/asm-matcher stages can consume.

Important symbols/configuration:
- `CodeGenInstAlias::ResultOperand::getMINumOperands()`: derives how many `MachineInstr` operands a result operand expands into, using `MIOperandInfo` when present.
- `matchSimpleOperand`: validates a single alias DAG argument against an instruction operand, covering register classes, register operands, `RegisterByHwMode`, concrete registers, `zero_reg`, immediates, and operand defs.
- `matchComplexOperand`: validates whole complex operands for `Operand` defs with suboperand structure.
- `CodeGenInstAlias` ctor: verifies `ResultInst` root is an `Instruction`, checks repeated named result args have consistent classes, walks instruction operands, skips certain tied operands, and builds `ResultOperands` plus `ResultInstOperandIndex`.

Dependencies/integration role:
- Integrates with `CodeGenInstruction`, `CodeGenRegisters`, and `CodeGenTarget` to validate alias result operands against real instruction operand schemas.
- Relies on TableGen `DagInit` structure and emits fatal errors on invalid alias specifications.

Risks:
- Alias parsing is strict and fatal; operand mismatches, missing names, extra args, or class incompatibilities terminate generation.
- Tied-operand skipping logic is subtle: tied single-operand registers may be omitted unless complex-operand structure forces explicit representation.
- `RegisterByHwMode` support is only partially annotated here (`TODO: Verify RegClassByHwMode usage`), indicating a potential validation gap.

Study notes:
- The constructor is effectively the entire parser/validator; reading it top-to-bottom gives the alias contract.
- `ResultInstOperandIndex` is important for later mapping from alias operands back to concrete instruction operand/suboperand positions.

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstAlias.h`
Purpose: declares the analyzed representation of an `InstAlias` definition.

Important symbols/configuration:
- `CodeGenInstAlias` stores `TheDef`, assembly string, raw `Result` DAG, decoded `ResultInst`, flattened `ResultOperands`, and `ResultInstOperandIndex`.
- Nested `ResultOperand` models one alias result operand as one of:
  - `K_Record`: named operand/class reference
  - `K_Imm`: immediate
  - `K_Reg`: concrete register or null `zero_reg`
- Factory constructors (`createRecord`, `createImmediate`, `createRegister`) and typed accessors encode this tagged-union design.

Dependencies/integration role:
- Serves as the stable intermediate form between TableGen record parsing and downstream instruction-alias emission/consumption.
- Depends only on forward declarations plus STL/`StringRef`, keeping the interface lightweight.

Risks:
- `ResultOperand` is manual tagged storage rather than `std::variant`; correctness depends on callers respecting `Kind`.
- `ResultInstOperandIndex` uses `-1` sentinel for “whole operand/no suboperand split”, so consumers must preserve that convention exactly.

Study notes:
- This header is compact; most semantics live in the `.cpp`.
- Understanding the distinction between flattened `ResultOperands` and instruction operand/suboperand coordinates is key.
