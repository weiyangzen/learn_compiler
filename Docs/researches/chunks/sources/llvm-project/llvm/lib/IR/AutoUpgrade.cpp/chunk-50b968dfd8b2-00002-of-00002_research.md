## `sources/llvm-project/llvm/lib/IR/AutoUpgrade.cpp`

This chunk implements IR auto-upgrade logic for legacy LLVM bitcode/IR constructs, mostly converting older metadata, attributes, data layouts, Objective-C runtime calls, and target-specific flags into current representations.

Important visible symbols:

- `UpgradeModuleFlags(Module &M)`: rewrites legacy module flags.
  - Converts PIC/PIE flag behaviors.
  - Normalizes ARM/AArch64 branch protection and return address signing flags from `Error` to `Min`.
  - Cleans Objective-C image info section strings by removing spaces.
  - Splits old packed Objective-C GC/Swift version information into separate Swift module flags.
  - Renames `amdgpu_code_object_version` to `amdhsa_code_object_version`.
  - Adds missing `"Objective-C Class Properties"` for ObjC modules.

- `UpgradeSectionAttributes(Module &M)`: trims spaces in Objective-C category list sections such as `__DATA, __objc_catlist`.

- `UpgradeFunctionAttributes(Function &F)`: upgrades legacy function/callsite attributes.
  - Converts dangling callsite `strictfp` to `nobuiltin`.
  - Removes type-incompatible return/argument attributes.
  - Converts `"implicit-section-name"` into an actual function section.
  - Converts string `"nooutline"` into enum `Attribute::NoOutline`.
  - Normalizes `"uniform-work-group-size"`.
  - Replaces `"amdgpu-unsafe-fp-atomics"` with metadata on floating-point `atomicrmw`.
  - Converts denormal FP string attributes into `DenormalFPEnv`.

- `copyModuleAttrToFunctions(Module &M)`: for ARM, Thumb, and AArch64 modules, copies selected security/protection module flags onto function attributes, then marks module flags with value `2` to indicate propagation occurred.

- `upgradeInstructionLoopAttachment(MDNode &N)`: upgrades old loop metadata tags from `llvm.vectorizer.*` to modern `llvm.loop.vectorize.*`, with special handling for `llvm.vectorizer.unroll` to `llvm.loop.interleave.count`.

- `UpgradeDataLayoutString(StringRef DL, StringRef TT)`: target-specific data layout migration.
  - SPIR/SPIR-V: adds global address space `G1`.
  - LoongArch64/RISC-V64: adds native `i32` support.
  - AMDGPU/AMDGCN: adds globals, non-integral address spaces, pointer layouts for address spaces 7/8/9, and ELF mangling.
  - SystemZ: ensures stack alignment.
  - AArch64/x86: adds special pointer address spaces.
  - SPARC/MIPS64/PPC64/Wasm: inserts `i128` alignment.
  - AIX PPC: inserts `f64:32:64`.
  - x86: adds `i128:128`, and adjusts MSVC 32-bit `f80` alignment.

- `UpgradeAttributes(AttrBuilder &B)`: normalizes attribute builder contents, including frame pointer attributes, `null-pointer-is-valid`, and `uniform-work-group-size`.

- `UpgradeOperandBundles(std::vector<OperandBundleDef> &Bundles)`: drops empty `clang.arc.attachedcall` operand bundles because modern form requires operands.

Dependencies visible in this chunk are LLVM IR core types and utilities: `Module`, `Function`, `CallBase`, `CallInst`, `Attribute`, `AttrBuilder`, `AttributeMask`, `Metadata`, `MDNode`, `MDTuple`, `MDString`, `ConstantAsMetadata`, `ConstantInt`, `Triple`, `Regex`, `StringRef`, `SmallVector`, `SmallString`, `raw_svector_ostream`, and `InstVisitor`.

Integration role: this file sits on the compatibility boundary for old LLVM IR/bitcode. The code is intentionally conservative and target-aware: it rewrites only recognized legacy forms into current canonical IR constructs so later passes can assume modern semantics.

Risks and edge cases:

- Metadata upgrades depend on exact string keys and operand shapes; malformed metadata is mostly skipped.
- Some changes alter ABI-relevant data layout strings, especially pointer address spaces, `i128`, `f80`, and AMDGPU layouts.
- `copyModuleAttrToFunctions` treats module flag value `2` as already propagated and returns early.
- Attribute conversion relies on legacy string values like `"true"`/`"false"`; unexpected strings may be preserved or dropped depending on helper behavior.
- The AMDGPU unsafe FP atomics upgrade only runs when the function body is loaded and non-empty.

Study notes: this chunk is useful for understanding LLVM’s bitcode compatibility strategy. It shows common upgrade patterns: detect legacy string metadata, rewrite to typed attributes or newer metadata, avoid changing malformed input, and encode target-specific historical ABI corrections in `UpgradeDataLayoutString`.
