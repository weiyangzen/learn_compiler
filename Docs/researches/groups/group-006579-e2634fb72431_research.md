## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVBuiltins.cpp`
Purpose: central lowering layer from demangled OpenCL/SPIR-V builtin calls and builtin/opaque types into SPIR-V `MachineInstr` sequences. It is largely table-driven via `SPIRVGenTables.inc`, but many groups still have custom lowering logic.

Important symbols/configuration:
- TableGen-backed records: `DemangledBuiltin`, `NativeBuiltin`, `GroupBuiltin`, `IntelSubgroupsBuiltin`, `AtomicFloatingBuiltin`, `GroupUniformBuiltin`, `GetBuiltin`, `ImageQueryBuiltin`, `IntegerDotProductBuiltin`, `ConvertBuiltin`, `VectorLoadStoreBuiltin`, plus builtin type/opencl type records near the end.
- Entry points:
  - `lookupBuiltinNameHelper(...)`: strips demangler noise, OpenCL/SPIR-V prefixes, and some `_R...` type suffixes using regex.
  - `mapBuiltinToOpcode(...)`: lightweight classification/lookup without full lowering.
  - `lowerBuiltin(...)`: main dispatcher from builtin group to per-group generator.
  - `lowerBuiltinType(...)`: lowers target extension / legacy opaque builtin types to SPIR-V type instructions.
- Lookup flow:
  - `lookupBuiltin(...)` parses name and argument type spellings from the demangled signature.
  - It retries lookup with signed/unsigned/float prefixes/suffixes to match overloaded builtins.
- Heavily reused helpers:
  - register/type helpers: `buildBoolRegister`, `buildLoadInst`, `buildBuiltinVariableLoad`, `updateRegType`.
  - memory model helpers: `getSPIRVMemSemantics`, `getSPIRVScope`, `buildScopeReg`, `buildMemSemanticsReg`.
  - generic wrapper emitter: `buildOpFromWrapper(...)`.
- Major lowering families: extended math, relational/group ops, atomics/barriers, image read/write/sample/query, enqueue/async copy, conversions, vector load/store, cooperative matrix, predicated/block/image INTEL extensions, spec constants, builtin variables/queries, arbitrary precision/floating-point ops.

Dependencies:
- SPIR-V backend infrastructure: `SPIRVGlobalRegistry`, `SPIRVSubtarget`, `SPIRVUtils`, SPIR-V enums/opcodes/types, intrinsic IDs.
- GlobalISel/MIR APIs: `MachineIRBuilder`, `MachineRegisterInfo`, `MachineInstrBuilder`, `LLT`, `Register`.
- LLVM IR type system: `Type`, `TargetExtType`, `VectorType`, `ArrayType`, `FunctionType`.
- Generated data from `SPIRVGenTables.inc` is essential; this file assumes lookup helpers like `lookupBuiltin`, `lookupNativeBuiltin`, `lookupExtendedBuiltin`, etc. exist.

Integration role:
- Sits between Clang/IR-level builtin naming conventions and the SPIR-V backend’s machine-level instruction/type construction.
- Normal builtin call path is: demangled name -> table lookup/group classification -> specialized MIR emission -> SPIR-V-specific types/decorations/capability checks.
- Type path bridges both modern `target("spirv.*")` types and older pointer-to-opaque-struct conventions.

Risks:
- Name parsing is string/regex based and therefore fragile to demangler spelling changes or new builtin naming variants.
- Many paths use `assert` or `report_fatal_error`; malformed MIR or unexpected signatures fail hard rather than degrade gracefully.
- Several comments mark technical debt/TODOs: duplicated constant/type tracking logic, reliance on specific instruction shapes (`getBlockStructInstr`), approximate load alignment/address space handling, partial opaque-pointer support, validation gaps for some image/subgroup ops.
- Extension/capability gating is scattered across generators; adding new builtins requires keeping lookup tables, capability checks, and custom emission logic in sync.
- Some semantics rely on exact constant operands in MIR (`getConstFromIntrinsic`, group operations, memory orders/scopes), so earlier legalization/combiner changes could break assumptions.

Study notes:
- Read `lowerBuiltin(...)` first; it is the control map for the whole file.
- Then trace a few representative families:
  - `generateAtomicInst` for memory model handling.
  - `generateReadImageInst` / `generateSampleImageInst` for image/sampler lowering.
  - `generateConvertInst` for decoration + opcode selection + extension gating.
  - `generateEnqueueInst` / `buildEnqueueKernel` for complex ABI-sensitive lowering.
- Type lowering is a second major subsystem; follow `parseBuiltinTypeNameToTargetExtType(...)` into `lowerBuiltinType(...)`.
- The file mixes pure table dispatch with bespoke MIR construction; when researching behavior, check both the group lookup and the helper routines it calls.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVBuiltins.h`
Purpose: public interface for the builtin-lowering and builtin-type-lowering services implemented in `SPIRVBuiltins.cpp`.

Important symbols/configuration:
- `lookupBuiltinNameHelper(...)`: exposed name-normalization helper, optionally returning `FPDecorationId`.
- `lowerBuiltin(...)`: main builtin call lowering API; returns `std::optional<bool>` so callers can distinguish “not a recognized builtin” from “recognized but lowering failed”.
- `mapBuiltinToOpcode(...)`: lightweight query interface for builtin classification/opcode/extinst lookup.
- Parsing helpers:
  - `parseBuiltinCallArgumentBaseType(...)`
  - `parseBuiltinTypeStr(...)`
  - `parseBuiltinCallArgumentType(...)`
  - `parseBuiltinTypeNameToTargetExtType(...)`
- `lowerBuiltinType(...)`: lowers builtin/opaque types to SPIR-V type instructions using `SPIRVGlobalRegistry`.

Dependencies:
- Declares APIs in terms of `SPIRVGlobalRegistry`, `MachineIRBuilder`, `CallBase`, LLVM `Type`, `TargetExtType`, and SPIR-V enums such as `InstructionSet` and `AccessQualifier`.
- This header is thin; implementation detail lives entirely in the `.cpp` and generated table helpers.

Integration role:
- Provides the SPIR-V backend’s callable surface for builtin recognition/lowering from other lowering passes/components.
- Also provides parsing utilities so other code can inspect demangled builtin signatures without duplicating the string parsing logic.

Risks:
- API shape exposes demangled-string dependence directly; callers must provide the exact expected builtin skeleton.
- `lowerBuiltin(...)` requires consistent register/type state (`OrigRet`, `OrigRetTy`, `Args`, registry contents), so misuse at call sites can trigger hard assertions in the implementation.

Study notes:
- The header cleanly separates three concerns: builtin call lowering, builtin type lowering, and demangled signature parsing.
- For behavior, this file is mostly a roadmap into the implementation rather than a source of logic by itself.
