## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSystemZ.td`
- Purpose: TableGen source for Clang’s SystemZ builtin catalog. It defines target-specific builtin names, prototypes, required prefixes, attributes, and CPU feature gates.
- Important symbols/configuration:
  - `include "clang/Basic/BuiltinsBase.td"` pulls in the common builtin schema.
  - `SystemZPrefix` fixes the default user-visible prefix to `__builtin_s390_`.
  - `SystemZTargetBuiltin` and `SystemZNoPrefixTargetBuiltin` are the local wrappers that set `Spellings`, `Prototype`, and optionally `RequiredNamePrefix`.
  - `let Features = ...` gates groups on target facilities such as `transactional-execution`, `vector`, `vector-enhancements-{1,2,3}`, `nnp-assist`, and `miscellaneous-extensions-4`.
  - `let Attributes = ...` attaches semantic flags like `NoThrow`, `Const`, `ReturnsTwice`, and `NoReturn`.
- Dependencies: relies on Clang’s builtin/TableGen framework plus target feature names understood elsewhere in Clang/LLVM. The prototypes use Clang vector spellings like `_Vector<16, unsigned char>` and scalar types like `__int128_t`.
- Integration role: this is the source-of-truth mapping from frontend builtin identifiers to SystemZ instruction-shaped operations. The dense vector sections mirror ISA chapters, so frontend type checking and later lowering depend on these exact signatures and feature tags.
- Risks:
  - Manual prototype or attribute mistakes would silently mis-model instruction semantics.
  - Prefix/no-prefix split is easy to misuse; transactional builtins intentionally bypass `__builtin_s390_`.
  - Many `...s` variants take trailing `int *` condition-code outputs; those are easy to misread or misdeclare.
- Study notes:
  - Read the file as grouped by ISA facility, not alphabetically.
  - Start with the two helper classes, then inspect feature blocks to understand which builtins are always present vs facility-gated.
  - The comments about direct instruction mapping and CC-returning variants are important for reasoning about ABI-visible behavior.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsVE.def`
- Purpose: top-level VE builtin definition list used by Clang’s macro-based builtin database machinery.
- Important symbols/configuration:
  - The `TARGET_BUILTIN` fallback maps to `BUILTIN` when a caller has not provided target-aware handling.
  - It defines a small hand-written set of VE builtins first: `pack_f32*` helpers and `vm512` extract/insert operations.
  - `#include "clang/Basic/BuiltinsVEVL.gen.def"` injects the bulk of the VE vector-length builtin inventory.
  - `#undef BUILTIN` and `#undef TARGET_BUILTIN` enforce macro hygiene after inclusion.
- Dependencies: depends on the caller defining `BUILTIN`, on the builtin type-string format documented in `clang/Basic/Builtins.def`, and on the generated companion file `BuiltinsVEVL.gen.def`.
- Integration role: acts as the stable entry point for VE builtins. Consumers include this file under different macro definitions to materialize enums, declarations, tables, or metadata.
- Risks:
  - Inclusion order matters: the local hand-written definitions precede the generated block.
  - Macro misuse by includers can change how these entries are interpreted.
  - Type encodings are compact and opaque, so review errors are easy.
- Study notes:
  - Treat this file mostly as a wrapper around the generated VEVL list.
  - The only real local content to inspect closely is the macro fallback and the few explicit builtins before the include.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsVEVL.gen.def`
- Purpose: massive VE vector-length builtin table expressed as repeated `BUILTIN(name, type, attrs)` entries.
- Important symbols/configuration:
  - Every row defines a builtin identifier, encoded prototype string, and attribute string; almost all use `"n"` attributes here.
  - Naming patterns encode operation family and operand form, e.g. load/store (`vld*`, `vst*`), arithmetic (`vadd*`, `vsub*`, `vmul*`, `vdiv*`), comparisons, shifts, floating-point ops, mask creation/manipulation, gather/scatter, reductions, and fences/control ops.
  - Suffix patterns matter: forms like `vvvl`, `vsvl`, `vvmvl`, `vvvMvl`, etc. distinguish scalar/vector inputs, mask width (`V256b` vs `V512b`), merge operands, and explicit vector-length arguments (`Ui` is ubiquitous at the end).
- Dependencies: consumed via `BuiltinsVE.def`; its type strings depend on Clang’s builtin encoding scheme and VE-specific vector/mask types such as `V256d`, `V256b`, and `V512b`.
- Integration role: this is the bulk declaration surface for VE intrinsics. Frontend builtin recognition, overload shape, and later instruction selection all depend on these rows matching the backend’s expectations.
- Risks:
  - The file is extremely repetitive, so copy/paste drift is a real maintenance hazard.
  - Encoded signatures are hard to audit manually; a single misplaced width or suffix changes semantics.
  - Closely related masked/unmasked or packed/unpacked variants are easy to confuse.
- Study notes:
  - Do not read linearly. Study by opcode family and decode suffix conventions first.
  - Compare neighboring rows to infer the operand-shape grammar from the data already present.
  - The recurring final `Ui` suggests vector-length is a first-class part of most builtin call signatures.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsWebAssembly.def`
- Purpose: WebAssembly-specific builtin database for Clang, covering core memory ops, feature-gated extensions, SIMD, relaxed SIMD, fp16, exception handling, atomics, reference types, and table operations.
- Important symbols/configuration:
  - Like VE, it defines a `TARGET_BUILTIN` fallback to `BUILTIN`.
  - Plain `BUILTIN` is used for always-available builtins; `TARGET_BUILTIN(..., FEATURE)` ties entries to target features such as `bulk-memory`, `exception-handling`, `atomics`, `nontrapping-fptoint`, `simd128`, `relaxed-simd`, `fp16`, `reference-types`, and `gc`.
  - Comments call out semantic subtleties, e.g. `__builtin_wasm_memory_size` is intentionally not `"c"` because it must be ordered with `memory.grow`.
  - Some reference-type/table builtins use custom type checking (`t` attribute) because the builtin type strings cannot fully express the required WebAssembly reference/address-space types.
- Dependencies: relies on the common builtin macro contract and Clang’s builtin type encoding. Feature strings must match WebAssembly target-feature handling elsewhere in the toolchain.
- Integration role: this file exposes frontend entry points for wasm instructions and proposal features that do not map cleanly to portable C/C++. The signatures and attributes influence semantic checks and whether codegen may assume purity, trapping, or special typing.
- Risks:
  - Feature-gated builtins are easy to expose incorrectly if feature names or availability checks drift.
  - Custom-typed reference/table builtins depend on extra Sema logic, so the declaration here is only part of the contract.
  - SIMD/fp16 sections are large and repetitive enough for signature mismatches to slip in.
- Study notes:
  - Read by feature block: memory/TLS, exceptions/atomics, scalar numeric conversions, SIMD, relaxed SIMD, fp16, then reference/table builtins.
  - Pay attention to attribute letters: they carry optimization and semantic meaning, not just documentation.
  - The comments around reference types are especially important because the declared `void*`-like signatures are not the full typing story.
