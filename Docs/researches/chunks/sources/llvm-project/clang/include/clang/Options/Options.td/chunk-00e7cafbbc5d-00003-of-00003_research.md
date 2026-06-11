## `sources/llvm-project/clang/include/clang/Options/Options.td`

Partial chunk of Clang’s TableGen option registry. This section defines command-line options for `cc1as`, `clang-cl`, and `clang-dxc`, plus aliases from MSVC/DXC spelling to Clang frontend, target, language, and codegen options.

Purpose:
- Declares option metadata consumed by LLVM/Clang TableGen to generate option parsing tables.
- Organizes options by visibility: `CC1AsOption`, `CLOption`, `DXCOption`, plus some `ClangOption`/`CC1Option`.
- Maps compatibility flags to canonical Clang flags through `Alias<>`, `AliasArgs<>`, and marshalling records.

Important symbols/configuration:
- `cl_Group`, `cl_compile_Group`, `cl_ignored_Group`: clang-cl option categories.
- Helper classes: `CLFlag`, `CLCompileFlag`, `CLIgnoredFlag`, `CLJoined`, `CLCompileJoined`, `CLJoinedOrSeparate`, `CLRemainingArgsJoined`.
- clang-cl aliases include `/D`, `/I`, `/U`, `/Zi`, `/Z7`, `/openmp`, `/fp:*`, `/W*`, `/O*`, `/Zc:*`, `/guard:*`, `/MD`, `/MT`, `/EH`, `/Fo`, `/Fe`, `/link`.
- Ignored clang-cl flags are explicitly modeled with `CLIgnoredFlag`/`CLIgnoredJoined`, often hidden from help.
- Unsupported clang-cl flags are still declared so the driver can diagnose or recognize them consistently.
- DXC support introduces `dxc_Group`, `DXCFlag`, `DXCJoinedOrSeparate`, and HLSL/DXIL/SPIR-V/Metal-related options.
- Several options use `MarshallingInfo*` to bind directly into compiler option structs:
  - `CodeGenOpts<"AllResourcesBound">`
  - `TargetOpts<"DxilValidatorVersion">`
  - `CodeGenOpts<"ResMayAlias">`
  - `LangOpts<"HLSLRootSigVer">`
  - `LangOpts<"HLSLRootSigOverride">`
  - `TargetOpts<"HLSLEntry">`
  - `LangOpts<"HLSLSpvUseUnknownImageFormat">`
  - `LangOpts<"HLSLSpvEnableMaximalReconvergence">`
  - `LangOpts<"EmitLogicalPointer">`
  - `LangOpts<"NoWasmOpt">`

Dependencies:
- Depends on LLVM TableGen option classes such as `Option`, `Flag`, `Joined`, `Separate`, `OptionGroup`, `Visibility`, `HelpText`, `Values`, `Alias`, `AliasArgs`, and `MarshallingInfo*`.
- Refers to many options defined elsewhere in the same TableGen file or included option definitions, such as `D`, `I`, `U`, `W_Joined`, `fopenmp`, `ffast_math`, `g_Flag`, `fsyntax_only`, `mstack_probe_size`, and target/language/codegen option structs.
- DXC root signature normalization depends on `llvm::dxbc::RootSignatureVersion`.

Integration role:
- Bridges frontend spellings across Clang’s GNU-like driver, MSVC-compatible `clang-cl`, assembler frontend `cc1as`, and DXC-compatible shader driver mode.
- Provides compatibility aliases so user-facing `/` options can lower to existing Clang `-f`, `-m`, `-W`, `-g`, and target options.
- Controls help text, option grouping, visibility, hidden/ignored status, and generated parser behavior.
- ABI/tooling-relevant flags include calling convention defaults (`/Gd`, `/Gr`, `/Gz`, `/Gv`, `/Gregcall*`), struct packing (`/Zp`), RTTI (`/GR`), exception handling (`/EH`), CodeView/debug hash options, COFF timestamp behavior, Control Flow Guard, ARM64EC, member pointer representation, and volatile semantics.

Risks:
- Alias mistakes can silently change compiler behavior, especially for ABI-affecting flags like calling conventions, packing, volatile semantics, TLS guards, exception handling, and member pointer layout.
- Visibility mistakes can expose internal options to the wrong driver mode or hide valid compatibility flags.
- Ignored options are compatibility-sensitive: marking a meaningful MSVC flag as ignored may surprise users.
- Joined vs separate spelling must match expected command-line syntax; wrong `KIND_*` selection can break parsing.
- DXC/HLSL options with `MarshallingInfo*` directly mutate compiler option state, so default values and enum normalization are behavior-critical.
- The chunk begins mid-definition, so the preceding `opt-record-*` context is incomplete.

Study notes:
- Read helper classes first; most definitions are compact instances of those option templates.
- Track aliases separately from non-aliases: aliases lower to existing Clang semantics, while non-aliases likely need explicit driver handling.
- For clang-cl compatibility, distinguish supported, ignored, and unsupported sections.
- For DXC, focus on visibility and marshalling because those options cross from driver compatibility into frontend/codegen state.
- Treat this file as declarative compiler ABI/configuration surface, not ordinary runtime code.
