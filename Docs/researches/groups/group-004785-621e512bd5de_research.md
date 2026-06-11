## `sources/llvm-project/clang/include/clang/Basic/BuiltinsLoongArchLSX.def`
This `.def` file is a flat builtin registry for LoongArch LSX vector intrinsics. Every entry is a `TARGET_BUILTIN(name, prototype, attrs, features)` and most are gated by `lsx`, with a small subset additionally requiring `frecipe`.

Important symbols/configuration:
- `TARGET_BUILTIN` is the only active declaration mechanism here.
- Prototype strings encode vector lane widths and signedness directly, e.g. `V16Sc`, `V8Us`, `V4f`, `V2d`, plus scalar pointer/immediate forms like `vC*`, `Ii`, `IUi`, `Ui`.
- Feature gating is mostly `"lsx"`; `__builtin_lsx_vfrecipe_*` and `__builtin_lsx_vfrsqrte_*` use `"lsx,frecipe"`.

Dependencies/integration role:
- Intended to be included by another builtin-generation context that defines `TARGET_BUILTIN`.
- It is the source of truth for Clang’s LSX builtin spellings, type signatures, and target feature checks.
- Coverage is broad: integer arithmetic, saturating ops, widening/narrowing ops, shifts/rotates, compares, loads/stores, lane insert/extract, mask/bit ops, floating-point ops, reductions/branch-like predicates.

Risks:
- The file is large and repetitive; copy/paste drift is the main maintenance risk.
- Type strings are dense and easy to get wrong, especially signed/unsigned widening families and mixed-sign variants like `_bu_b`, `_du_d`.
- Feature gating errors would silently mis-expose instructions to the frontend.
- Immediate semantics are only visible as scalar integer parameters here; range validation is not expressed in this file.

Study notes:
- Read by opcode family, not linearly: arithmetic, widening, shifts, compares, memory, floating-point.
- Naming is systematic: suffixes encode element width and signedness; `ev/od` means even/odd lanes, `wev/wod` widening even/odd, `sat/ss/avg/avgr` map closely to instruction classes.
- Cross-checking similar LSX/MIPS MSA families is useful because many signatures mirror common SIMD patterns.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsMips.def`
This file is the MIPS builtin database in older `.def` style. It mixes classic MIPS DSP Rev 1/2 intrinsics with a very large MSA SIMD builtin set.

Important symbols/configuration:
- Uses `BUILTIN(name, prototype, attrs)` only; unlike LSX/PPC, there is no per-entry feature string in the visible entries.
- Comments partition the file into `MIPS DSP Rev 1`, `MIPS DSP Rev 2`, and `MIPS MSA`.
- Attribute strings are mostly `"n"` or `"nc"`; the meaning is not defined here, but they are part of Clang builtin metadata.

Dependencies/integration role:
- Conforms to the generic `clang/Basic/Builtins.def` database format per the file comment.
- Supplies Clang spellings and prototype encodings for MIPS-specific builtins.
- MSA coverage closely mirrors a vector ISA surface: arithmetic, saturation, compares, loads/stores, inserts/copies, FP arithmetic, conversions, shuffles, and control-like predicates (`bz`, `bnz`).

Risks:
- Since feature gating is not visible per builtin in this file, exposure likely depends on other target-side logic; that separation can make auditing availability harder.
- Prototype strings use many near-identical signed/unsigned vector forms; mismatches would be hard to spot.
- Some comments note implementation compromises, e.g. `ffql/ffqr` “use integers since long _Fract is not implemented,” which is an ABI/user-model sharp edge.

Study notes:
- The DSP sections are small and scalar/packed-data oriented; the MSA section is the main SIMD corpus.
- Many MSA names parallel LSX names (`addv`, `maxi`, `sat`, `slli`, `splat`, `ld/st`), which helps pattern recognition.
- End-of-file `#undef BUILTIN` shows this file is meant for macro re-inclusion, not standalone compilation.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsNVPTX.td`
This is a TableGen builtin specification for NVPTX/NVVM. It does more than list builtins: it builds feature-compatibility classes for SM versions and PTX versions, then attaches those to thousands of builtin definitions.

Important symbols/configuration:
- Includes `clang/Basic/BuiltinsBase.td`.
- Feature-model classes:
  - `SMFeatures`, `PTXFeatures`
  - `SMa<...>` for accelerated `a` GPUs
  - `SM_Base`, `SM_Instantiate` generate compatibility sets like `SM_90`, `SM_100a`, etc.
  - `PTX_InstantiateLoop` generates `PTX42` through `PTX92`.
- Builtin classes:
  - `NVPTXBuiltin`
  - `NVPTXBuiltinSM`
  - `NVPTXBuiltinPTX`
  - `NVPTXBuiltinSMAndPTX`
- Attribute blocks group common metadata such as `[NoThrow, Const]`, `[NoReturn]`, `[NoThrow]`.

Dependencies/integration role:
- This is a declarative frontend ABI surface for NVVM/PTX intrinsics.
- The generated SM/PTX feature strings control when builtins are visible.
- Builtins span special registers, math, atomics, warp vote/shuffle/match, barriers, async copy, mbarrier, address-space predicates, image builtins, and WMMA/MMA families.
- Uses Clang-specific prototype syntax including `_Vector`, `_ExtVector`, address-space-qualified pointers, `_Constant`, and varargs.

Risks:
- Feature construction is nontrivial; mistakes in the `SM_Base`/`SM_Instantiate` logic could misgate entire builtin families across GPU generations.
- This file mixes old always-available NVVM builtins with tightly versioned new features; regressions are likely to be target-availability issues rather than type issues.
- Many builtins differ only in suffixes like `ftz`, `sat`, `relu`, `oob`, `NaN`, `abs`; maintaining semantic consistency is hard.
- Address-space-qualified prototypes are ABI-sensitive and easy to mishandle.

Study notes:
- Start with the class hierarchy and generated feature symbols before reading builtin bodies.
- The file is organized by functional domain, not by instruction chronology.
- The SM/PTX gating is the key thing to understand; the builtin list itself is mostly systematic once the naming scheme is familiar.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsPPC.def`
This is the PowerPC builtin database and the most structurally complex `.def` file in the set. It supports ordinary builtins, target-gated builtins, and a parallel custom builtin system for MMA/paired-vector operations that require special type checking or lowering.

Important symbols/configuration:
- Macro layer:
  - `BUILTIN`
  - `TARGET_BUILTIN`
  - `CUSTOM_BUILTIN`
  - `UNALIASED_CUSTOM_BUILTIN`
  - `UNALIASED_CUSTOM_MMA_BUILTIN`
- The custom builtin comment documents its mini type language: `i`, `V`, `W`, `C`, `*`, plus accumulation flag.
- Compatibility logic:
  - Fallback definition of `TARGET_BUILTIN` to `BUILTIN`
  - GCC-compat undef section for renamed builtins
- Feature strings are extensive: `altivec`, `vsx`, `power8-vector`, `power9-vector`, `power10-vector`, `mma`, `paired-vector-memops`, `htm`, `float128`, `future-vector`, and ISA-version flags.

Dependencies/integration role:
- This file is both a builtin registry and a specification for custom semantic/codegen handling.
- Standard builtins cover scalar PPC instructions, memory barriers, atomics, floating-point control, Altivec/VSX vector ops, HTM, BCD, crypto, float128 helpers, and AMO ops.
- Custom builtins define MMA and future-vector operations whose types are too target-specific for normal prototype strings.

Risks:
- Macro complexity is the main maintenance risk; a consumer must define the right macro set for the intended pass.
- Custom builtin type descriptors are compact but opaque; a mismatch between descriptor interpretation and lowering would be subtle.
- Many entries are target-version gated, and some “future” features coexist with shipped ones, so availability policy is easy to regress.
- The file itself admits incompleteness and some placeholder typing (`__builtin_altivec_vaddcuw`), which is a visible quality caveat.

Study notes:
- Read the macro definitions and comments first; otherwise the MMA section is not understandable.
- The file is really three databases in one: scalar PPC, Altivec/VSX vector builtins, and custom MMA/future-vector builtins.
- The generated positive/negative MMA variants via `UNALIASED_CUSTOM_MMA_BUILTIN` are a key deduplication pattern.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCV.td`
This is the top-level RISC-V builtin TableGen file. It defines the generic `RISCVBuiltin` wrapper, adds core scalar/crypto/hint builtins, and then composes in vendor/extension-specific subfiles.

Important symbols/configuration:
- Includes `clang/Basic/BuiltinsBase.td`.
- `class RISCVBuiltin<string prototype, string features = ""> : TargetBuiltin`
  - Spelling is auto-prefixed as `__builtin_riscv_<NAME>`.
- Uses attribute grouping heavily: `[NoThrow, Const]`, `[CustomTypeChecking]`, `[NoThrow]`.
- Feature strings map directly to ISA extensions: `zbb`, `zbc`, `zbkc`, `zbkx`, `zbkb`, `zknd`, `zkne`, `zknh`, `zksed`, `zksh`, `zihintntl`, `zihintpause`, plus `32bit`/`64bit`.

Dependencies/integration role:
- Central entry point for RISC-V scalar builtins in TableGen form.
- Pulls in extension-specific databases via:
  - `BuiltinsRISCVXCV.td`
  - `BuiltinsRISCVXAndes.td`
  - `BuiltinsRISCVXMIPS.td`
- Visible builtins are mostly scalar bit-manipulation, crypto, and hint instructions.

Risks:
- Feature expressions combine alternatives (`zbc|zbkc`) and XLEN selectors (`32bit`, `64bit`); exposing the wrong overload on the wrong XLEN is the obvious risk.
- `_Constant unsigned int` parameters encode immediate-style operands in prototypes, but operand-range constraints are not visible here.
- `ntl_load` and `ntl_store` are variadic with `CustomTypeChecking`, so correctness depends on out-of-file sema logic.

Study notes:
- This file is small because it delegates vendor/auxiliary extensions to included subfiles.
- The naming is cleanly grouped by ISA extension chapter; it is easy to map against the RISC-V extension taxonomy.
- Good first read for understanding how modern Clang target builtins are expressed in TableGen.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXAndes.td`
This subfile defines Andes-specific RISC-V builtins under a separate spelling namespace.

Important symbols/configuration:
- `class RISCVXAndesBuiltin` prefixes spellings as `__builtin_riscv_nds_<NAME>`.
- Two feature areas are visible:
  - `xandesperf` with 32-bit and 64-bit variants of `ffb`, `ffzmism`, `ffmism`, `flmism`
  - `xandesbfhcvt` with bf16/float conversions

Dependencies/integration role:
- Included from `BuiltinsRISCV.td`; it depends on `TargetBuiltin` via the already-included base definitions.
- Extends the generic RISC-V builtin surface with vendor-prefixed Andes intrinsics.

Risks:
- Namespace split from core `__builtin_riscv_` builtins means frontend users need the right spelling family.
- The perf intrinsics differ only by suffix and XLEN; wrong-width exposure would be easy to miss.
- BF16 support is narrow and likely sensitive to backend/type support.

Study notes:
- Small file, easy to audit fully.
- The link in the comment to Andes intrinsic docs indicates this file is likely a direct transcription layer from vendor documentation.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXCV.td`
This file defines CORE-V (`cv`) RISC-V extension builtins.

Important symbols/configuration:
- `class RISCVXCVBuiltin` prefixes spellings as `__builtin_riscv_cv_<NAME>`.
- All visible builtins are under `xcvalu` and marked `[NoThrow, Const]`.
- Exposed operations include signed/unsigned comparisons, sign/zero extension helpers, clipping, and add/sub with narrow/rounded variants (`addN`, `addRN`, `subN`, `subRN`, etc.).

Dependencies/integration role:
- Included by `BuiltinsRISCV.td`.
- Provides a compact vendor-extension surface without its own extra includes or custom checking.

Risks:
- Overload families are close in name and differ only by signedness or rounding suffixes, so prototype drift is plausible.
- All results use plain C integer types; if backend semantics depend on saturation or narrowing details, those constraints are not visible here.

Study notes:
- This is a straightforward extension file: one class, one feature block, one family of ALU helpers.
- Easier to reason about than the Andes file because there are no mixed feature namespaces.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXMIPS.td`
This is a very small RISC-V extension file for MIPS-style execution control instructions.

Important symbols/configuration:
- Uses `RISCVBuiltin` directly rather than defining a separate subclass.
- Feature gate is `xmipsexectl`.
- Builtins:
  - `mips_pause`
  - `mips_ehb`
  - `mips_ihb`

Dependencies/integration role:
- Included by `BuiltinsRISCV.td`.
- Demonstrates that the RISC-V builtin surface can host foreign-style vendor/compatibility extensions without changing the spelling prefix model.

Risks:
- The file comment says “MIPS-specific builtin database,” but the actual spellings are RISC-V builtins gated by an `xmipsexectl` feature; that naming overlap can confuse maintainers.
- All three are marked `[NoThrow, Const]` despite `void()` signatures; consumers must rely on convention, not rich semantics, to understand them.

Study notes:
- Minimal file; the main thing to notice is reuse of the top-level `RISCVBuiltin` class from the parent file.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVBase.td`
This is the shared base layer for SPIR-V builtins.

Important symbols/configuration:
- Includes `clang/Basic/BuiltinsBase.td`.
- `class SPIRVBuiltin<string prototype, list<Attribute> Attr> : Builtin`
  - Spelling prefix: `__builtin_spirv_`
  - Always prepends `NoThrow` by concatenating `[NoThrow]` with the provided attribute list.

Dependencies/integration role:
- Common foundation reused by the SPIR-V CL, common, and Vulkan-specific builtin files.
- Centralizes spelling policy and default attribute behavior.

Risks:
- `NoThrow` is injected unconditionally, so child files repeating `NoThrow` in their explicit attribute lists create redundant metadata.
- This is `Builtin`, not `TargetBuiltin`; target gating is not modeled at this layer.

Study notes:
- Very small, but important because all later SPIR-V builtin declarations inherit its spelling and attribute policy.
- The fact that attributes are list-concatenated is the key implementation detail.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVCL.td`
This file defines a few OpenCL-flavored SPIR-V builtins.

Important symbols/configuration:
- Includes `BuiltinsSPIRVBase.td`.
- Builtins:
  - `generic_cast_to_ptr_explicit`
  - `global_size`
  - `global_offset`
  - `subgroup_max_size`
- Uses explicit attribute lists, including `CustomTypeChecking` on the pointer cast helper.

Dependencies/integration role:
- Extends the shared SPIR-V builtin namespace with CL/runtime-query helpers.
- Depends on `SPIRVBuiltin` for spelling and default `NoThrow`.

Risks:
- `generic_cast_to_ptr_explicit` uses `void*(void*, int)` plus custom checking; the real semantic constraints are not encoded in the prototype.
- As in the base file, explicit `NoThrow` duplicates the base-class-added `NoThrow`.

Study notes:
- This file is intentionally narrow; it looks like a frontend convenience layer for runtime/environment queries rather than a broad instruction surface.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVCommon.td`
This is the shared SPIR-V builtin set used across SPIR-V environments.

Important symbols/configuration:
- Includes `BuiltinsSPIRVBase.td`.
- Runtime/workgroup builtins:
  - `num_workgroups`, `workgroup_size`, `workgroup_id`
  - `local_invocation_id`, `global_invocation_id`
  - subgroup queries (`subgroup_size`, `num_subgroups`, `subgroup_id`, `subgroup_local_invocation_id`)
- Math/helper builtins:
  - `distance`, `length`, `smoothstep`
  - `subgroup_ballot`, `subgroup_shuffle`
  - `group_barrier`

Dependencies/integration role:
- Provides common SPIR-V frontend builtins independent of CL/Vulkan-specific extras.
- Uses generic prototypes like `void(...)` for polymorphic builtins, relying on `CustomTypeChecking` where necessary.

Risks:
- Variadic-plus-custom-checking builtins hide their true typing rules from the declaration site.
- `group_barrier` has no visible arguments, so any scope/memory semantics must be elsewhere.
- `subgroup_ballot` hardcodes `_ExtVector<4, uint32_t>` as the result shape, which is an ABI-relevant frontend choice.

Study notes:
- The visible split is “execution environment queries” vs “generic math/subgroup helpers.”
- For auditing, the custom-checking entries are the ones that need follow-up in sema/lowering code.

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVVK.td`
This file adds Vulkan/shader-style SPIR-V builtins on top of the common SPIR-V base.

Important symbols/configuration:
- Includes `BuiltinsSPIRVBase.td`.
- Builtins:
  - `reflect`
  - `faceforward`
  - `refract`
  - `ddx`
  - `ddy`
  - `fwidth`
- Most use `void(...)` with `CustomTypeChecking`, except `reflect`, which is variadic without custom checking.

Dependencies/integration role:
- Vulkan-specific extension layer in the shared `__builtin_spirv_` namespace.
- Uses the base class for spelling and default `NoThrow`.

Risks:
- Heavy use of variadic prototypes means the declarations carry little type information by themselves.
- `reflect` lacking `CustomTypeChecking` while neighboring geometric builtins have it stands out and is worth verifying against intended overload behavior.
- Differential builtins (`ddx`, `ddy`, `fwidth`) have shader-stage semantics not represented here.

Study notes:
- This is a thin declarative layer; the real behavior is almost certainly elsewhere.
- The main value of the file is naming, availability in the frontend, and tagging which builtins need special type checking.
