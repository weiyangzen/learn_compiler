# Chunk Research: chunk_8ebe99bae5e4_0001

Source path: `sources/llvm-project/flang/lib/Optimizer/Builder/IntrinsicCall.cpp`
Line range: 1-6132

## Scope

This chunk covers the front half of Flang FIR intrinsic lowering. It defines the intrinsic dispatch tables, math runtime matching, wrapper outlining machinery, common `fir::ExtendedValue` conversion helpers, and concrete generators from `ABORT` through the beginning of `IEEE_VALUE`. The requested range ends mid-function at line 6132, inside `IntrinsicLibrary::genIeeeValue`.

## APIs And Entry Points

- Public/free helpers in namespace `fir`: `getAbsentIntrinsicArgument`, `genericName`, `lookupRuntimeGenerator`, `lookupIntrinsicHandler`, `crashOnMissingIntrinsic`, free `genIntrinsicCall`, and the math-library call helpers `genLibCall` and `genLibSplitComplexArgsCall`.
- Core class methods implemented here: `IntrinsicLibrary::genIntrinsicCall`, `genElementalCall` specializations, `invokeGenerator` overloads, `getRuntimeCallGenerator`, `getUnrestrictedIntrinsicSymbolRefAttr`, `readAndAddCleanUp`, `genRuntimeCall`, and many `IntrinsicLibrary::gen*` intrinsic bodies.
- Dispatch data:
  - `handlers[]` maps generic intrinsic/procedure names to `IntrinsicHandler` entries, argument-lowering rules, elemental flags, and generator variants.
  - `mathOperations[]` maps math operation names and function types to MLIR math/complex op generators, libm calls, LLVM intrinsic names, or Flang runtime names.
  - `mathOps` is a `StaticMultimapView<MathOperation>` over `mathOperations`.
- Command-line knobs:
  - `-outline-intrinsics` forces intrinsic wrapper emission.
  - `-math-runtime={fast,relaxed,precise}` chooses MLIR op vs runtime behavior where possible.
  - `-force-mlir-complex` prevents complex libm lowering in favor of MLIR complex ops.

## Dispatch And Control Flow

1. A caller asks `lookupIntrinsicHandler(builder, intrinsicName, resultType)` or uses `IntrinsicLibrary::genIntrinsicCall`.
2. `genericName` strips `__builtin_` and intrinsic-module suffixes to produce the generic lookup key.
3. Lookup first searches `handlers[]`, then PPC handlers for PPC targets, then CUDA handlers, then math runtime entries for function intrinsics. Subroutine intrinsics without explicit handlers fail.
4. `genIntrinsicCallHelper` visits either an `IntrinsicHandler` generator variant or a runtime-generator range.
5. Handler calls route through `invokeHandler`, which accounts for elemental vs non-elemental lowering and optional wrapper outlining.
6. Runtime math calls derive an MLIR `FunctionType`, find an exact or nearest `MathOperation`, convert arguments/results as needed, and then generate either an MLIR op or a library/runtime call.
7. Missing or unsupported intrinsics call `crashOnMissingIntrinsic`, which classifies diagnostics as intrinsic module procedure, coarray intrinsic, or generic intrinsic TODO.

Wrapper outlining uses `mangleIntrinsicProcedure` to synthesize internal `fir.<intrinsic>.<result>.<args...>` functions. `getWrapper` creates the wrapper, builds a local `FirOpBuilder`, optionally loads reference arguments, invokes the underlying generator, and returns or stores no result for subroutines. Outlining refuses absent optional arguments because the wrapper signature cannot represent their unknown types.

## Math Runtime Matching

`mathOperations[]` contains entries for scalar real, complex, integer power, selected f80/f128, and runtime-only operations such as Bessel and remainder. Matching is type-driven:

- `FunctionDistance` ranks near matches by narrowing argument conversions, extending result conversions, non-extending result conversions, and non-narrowing argument conversions.
- `searchMathOperation` returns exact matches first and records the best near match.
- `checkPrecisionLoss` emits an MLIR error if a near match would narrow arguments or extend results.
- `genMathOp<T>` emits MLIR math ops unless precise mode and a runtime symbol require a conservative call.
- `genComplexMathOp<T>` prefers libm complex calls when available unless MLIR complex is forced, approximate fast-math is enabled, or the target is AMDGPU.
- `genLibCall` creates or reuses a `func.func`, marks runtime-created functions with FIR runtime metadata, handles AIX `clog` naming, and falls back to an indirect call through a converted function pointer if a user-visible function with the same name has a mismatched signature.

## State And Data Model

- `IntrinsicLibrary` carries the mutable lowering context: `FirOpBuilder &builder`, `mlir::Location loc`, optional `AbstractConverter *converter`, and `resultMustBeFreed`.
- `fir::ExtendedValue` variants are the main argument/result carrier for nontrivial Fortran values: scalars, characters, arrays, boxes, mutable boxes, and absent optionals.
- Absence is represented by missing bases in `ExtendedValue` or null `mlir::Value`s. Static absence helpers are used heavily; dynamic optional handling is explicit and uneven across handlers.
- Temporary descriptor results are represented as `fir::MutableBoxValue`s created by `createTempMutableBox`; runtime functions allocate into the mutable box; `readAndAddCleanUp` reads the result, marks array/box/character results as needing cleanup, or immediately frees scalar temporaries after loading.
- IEEE support code stores derived-type payloads by using `getFieldRef` to address fields inside `ieee_class_type`, `ieee_round_type`, flag/status/modes records, and related module types.

## Intrinsic Families In This Chunk

- Scalar arithmetic and conversion: `ABS`, `AINT`, `ANINT`, `CEILING`, `FLOOR`, `DIM`, `DPROD`, `CMPLX`, `CONJG`, trigonometric degree/pi variants, and `EXPONENT`/`FRACTION`.
- Reductions and transformational arrays: `ALL`, `ANY`, `COUNT`, `CSHIFT`, `EOSHIFT`, `DOT_PRODUCT`, `FINDLOC`, and generic reduction helper support for `IALL`, `IANY`, `IPARITY`, `PRODUCT`, `SUM` style calls.
- Bessel range intrinsics: scalar forms call runtime directly; three-argument range forms allocate a rank-1 result and generate conditionals for `x == 0`, `n1 < n2`, `n1 == n2`, and `n1 > n2` before calling specialized runtime helpers.
- Bit intrinsics: unsigned/signless lowering for `BGE/BGT/BLE/BLT`, `BTEST`, `IAND`, `IBCLR`, `IBITS`, `IBSET`, `DSHIFTL`, and `DSHIFTR`.
- C interoperability: `C_LOC`, `C_DEVLOC`, `C_FUNLOC`, `C_ASSOCIATED`, `C_F_POINTER`, `C_F_PROCPOINTER`, `C_F_STRPOINTER`, and pointer comparison helpers. CUDA device/global descriptor special cases are handled for some pointer association paths.
- Coarray module intrinsics in this chunk: `CO_BROADCAST`, `CO_MAX`, `CO_MIN`, `CO_SUM`, and `GET_TEAM`, which require `converter->checkCoarrayEnabled()` and emit `mif` dialect operations.
- Command/process/environment intrinsics: `COMMAND_ARGUMENT_COUNT`, `CHDIR`, `CPU_TIME`, `DATE_AND_TIME`, `EXECUTE_COMMAND_LINE`, `ETIME`, `EXIT`, `FLUSH`, `FREE`, `FSEEK`, `FTELL`, `GETCWD`, `GET_COMMAND`, `GET_COMMAND_ARGUMENT`, `GET_ENVIRONMENT_VARIABLE`, `GETGID`, `GETPID`, `GETUID`, and `HOSTNM`.
- Character intrinsics in this range: `CHAR`, `ICHAR`, `F_C_STRING`; later character intrinsics are only registered in `handlers[]` here and implemented after this chunk.
- IEEE intrinsics: classification constants, `genIsFPClass`, `genQNan`, exception raising, type comparisons, `IEEE_CLASS`, `IEEE_COPY_SIGN`, flag/halting/status/modes/rounding/underflow get/set helpers, `IEEE_INT`, finite/nan/negative/normal tests, `IEEE_LOGB`, max/min variants, quiet/signaling comparisons, `IEEE_REAL`, `IEEE_REM`, `IEEE_RINT`, `IEEE_SIGNBIT`, support queries, `IEEE_UNORDERED`, and the start of `IEEE_VALUE`.

## Dependencies

- FIR/HLFIR builders and dialect ops: `FirOpBuilder`, `FIROps`, `FIROpsSupport`, `BoxValue`, `MutableBox`, `hlfir::DeclareOp`, `mif` coarray ops.
- Runtime builder layers: allocatable, character, command, derived, exceptions, execute, inquiry, intrinsics, numeric, reduction, stop, transformational, CUDA descriptor helpers.
- MLIR dialects: arithmetic, complex, func, LLVM, math, vector; code directly creates `mlir::math`, `mlir::complex`, `mlir::LLVM::IsFPClass`, `fir::IfOp`, `fir::CallOp`, `fir::ResultOp`, and descriptor operations.
- LLVM support: command-line options, debug logging, APFloat/APInt manipulation, target triple checks, and `StaticMultimapView`.
- External/runtime ABI names come from `RTNAME_STRING(...)`, `_FORTRAN_RUNTIME_IEEE_*` constants, C/libm names, and fenv functions.
- PPC and CUDA extension lookup/generation is delegated to included `PPCIntrinsicCall.h` and `CUDAIntrinsicCall.h` helpers.

## Risks And Edge Cases

- `handlers[]` and `mathOperations[]` must remain sorted; compile-time assertions catch ordering mistakes but not semantic mismatches in argument lowering rules.
- Optional arguments are partly static and partly dynamic. Some generators explicitly emit runtime presence checks, while outlined wrappers and some runtime fallback paths still reject absent optionals with TODO/fatal behavior.
- `toExtendedValue` cannot handle descriptor or derived-type scalar values in wrapper contexts and emits fatal errors for boxes/records outside supported scalar/array/character cases.
- `genLibCall` tolerates symbol-name collisions by indirect-calling a type-cast function pointer; the code warns this may be undefined behavior.
- Array-producing runtime paths rely on mutable boxes and cleanup signaling. Missing `setResultMustBeFreed` handling would leak runtime-allocated results; incorrect scalar/array result type construction would corrupt descriptor expectations.
- Several generators assume semantically valid Fortran calls via asserts, for example bit positions/ranges, ranks, pointer shapes, and IEEE type layout assumptions.
- IEEE code is target- and ABI-sensitive: fenv mode/status support is gated on `__GLIBC_USE_IEC_60559_BFP_EXT`, SPARC mode storage uses heap allocation, f80 has special explicit-significand handling, BF16 has bitcast workarounds, and runtime constants must match module derived-type encodings.
- `genChdir` contains an apparent stray `statusAddr.dump()` debug print in the subroutine path; this could be noisy if reached.
- Coarray methods dereference `converter`; call sites must ensure an `AbstractConverter` is available for coarray lowering.

## Unresolved Cross-Chunk References

- The requested range ends inside `genIeeeValue`; the value-table cases after the first `kind=2` entries, table global creation, lookup, bitcast/assembly of f128 values, and function return are in the next chunk.
- Many handlers registered in `handlers[]` are implemented after line 6132, including `IEOR`, `INDEX`, `IOR`, `IPARITY`, `IRAND`, `IS_CONTIGUOUS`, `ISHFT`, `ISHFTC`, `LBOUND`, `LEN`, `LEN_TRIM`, character comparisons, `LOC`, `MATMUL`, `MERGE`, `MOD`, `MOVE_ALLOC`, `NEAREST`, `NINT`, `NULL`, `PACK`, `PRESENT`, `PRODUCT`, random intrinsics, `RESHAPE`, `SCALE`, `SHAPE`, `SIZE`, `SPREAD`, `SUM`, `TRANSFER`, `TRANSPOSE`, extrema/location/value intrinsics, and exported helpers near the end of the file.
- `genReduction` in this chunk is generic and is reused by reduction generators whose definitions appear later.
- `genShift`, `genNearest`, and several runtime-backed helper implementations referenced by this chunk are defined later in this file or in runtime builder headers.
- PPC/CUDA intrinsic handler tables and math-operation ranges are external to this file chunk; only the lookup integration is visible here.
