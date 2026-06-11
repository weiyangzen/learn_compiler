## `sources/llvm-project/llvm/test/TableGen/x86-fold-tables.td`
Purpose: lit/TableGen golden test for the X86 fold-table emitter. Config: two `RUN:` lines generate fold tables from `lib/Target/X86/X86.td` with `llvm-tblgen -gen-x86-fold-tables -asmwriternum=1`, then `diff` against `x86-fold-tables.inc`; comments document the manual repair path via `X86ManualFoldTables.def` or emitter logic. Dependencies/integration: depends on X86 target `.td` inputs and the tblgen backend; it guards ABI-relevant opcode-folding metadata generation. Risks/study notes: failures usually mean emitter heuristics or manual overrides drifted, not necessarily the test itself.

## `sources/llvm-project/llvm/test/TableGen/x86-instr-mapping.inc`
Purpose: checked-in golden output for X86 instruction-mapping generation. Important symbols: `X86TableEntry` (`OldOpc`, `NewOpc`, comparison helpers) plus several macro-gated static tables such as `X86CompressEVEXTable`, `X86NFTransformTable`, `X86ND2NonNDTable`, and `X86SSE2AVXTable`; `checkPredicate` adds subtarget gating for some compressed-EVEX mappings via `X86Subtarget` feature queries like `hasAVXIFMA`, `hasAVXVNNI`, and related predicates. Dependencies/integration: consumed by code compiled with the corresponding `GET_X86_*` macros; entries refer to `X86::` opcode enums generated elsewhere, so this file is part of backend opcode canonicalization/compression/transform machinery. Risks/study notes: it is auto-generated and extremely brittle to backend naming or feature-predicate changes; mismatched feature checks would silently enable bad opcode rewrites, and the table size makes manual review hard except by pattern class.

## `sources/llvm-project/llvm/test/TableGen/x86-instr-mapping.td`
Purpose: lit/TableGen golden test for X86 instruction-mapping generation. Config: `llvm-tblgen -gen-x86-instr-mapping` against `X86.td`, then `diff` against the checked-in `x86-instr-mapping.inc`; comments point maintainers to `X86ManualInstrMapping.def` or `X86InstrMappingEmitter.cpp` when regeneration diverges. Dependencies/integration: validates backend-emitted opcode mapping tables used by X86 lowering/transform code. Risks/study notes: comments still say “fold tables,” which is harmless but mildly confusing documentation drift.

## `sources/llvm-project/llvm/test/TestRunner.sh`
Purpose: compatibility wrapper for the old test entrypoint. Important symbols/config: prints a deprecation warning and `exec`s `llvm-lit "$@"`. Dependencies/integration: depends on `llvm-lit` being in `PATH`; keeps legacy scripts working while delegating to the real runner. Risks/study notes: no fallback if `llvm-lit` is missing.

## `sources/llvm-project/llvm/test/ThinLTO/AArch64/lit.local.cfg`
Purpose: local lit gate for AArch64 ThinLTO tests. Config: marks the directory unsupported unless `"AArch64"` appears in `config.root.targets`. Dependencies/integration: relies on parent lit config exposing registered targets; prevents target-specific tests from running on unsupported builds. Risks/study notes: uses `config.root.targets`, so behavior depends on the root config populating that collection consistently.

## `sources/llvm-project/llvm/test/ThinLTO/AMDGPU/lit.local.cfg`
Purpose: target gate for AMDGPU ThinLTO tests. Config: `config.unsupported = True` unless `"AMDGPU"` is in `config.root.targets`. Dependencies/integration: lit-only filter to keep the suite aligned with configured backends. Risks/study notes: simple and low risk.

## `sources/llvm-project/llvm/test/ThinLTO/X86/lit.local.cfg`
Purpose: target gate for X86 ThinLTO tests. Config: disables the directory unless `"X86"` is registered in `config.root.targets`. Dependencies/integration: same pattern as other target-local ThinLTO suites. Risks/study notes: none beyond dependence on root target metadata.

## `sources/llvm-project/llvm/test/Transforms/AggressiveInstCombine/AArch64/lit.local.cfg`
Purpose: AArch64-only filter for AggressiveInstCombine tests. Config/integration: unsupported unless `"AArch64"` is in `config.root.targets`; keeps architecture-specific IR expectations isolated. Risks/study notes: straightforward gating.

## `sources/llvm-project/llvm/test/Transforms/AggressiveInstCombine/AMDGPU/lit.local.cfg`
Purpose: AMDGPU-only filter for AggressiveInstCombine tests. Config: unsupported unless `"AMDGPU"` is present. Dependencies/integration: lit target filtering. Risks/study notes: minimal.

## `sources/llvm-project/llvm/test/Transforms/AggressiveInstCombine/ARM/lit.local.cfg`
Purpose: ARM-only filter for AggressiveInstCombine tests. Config: disables tests when `"ARM"` is absent from `config.root.targets`. Integration/risk: standard per-target lit gating.

## `sources/llvm-project/llvm/test/Transforms/AggressiveInstCombine/X86/lit.local.cfg`
Purpose: X86-only filter for AggressiveInstCombine tests. Config: unsupported unless `"X86"` is built. Integration/risk: standard lit gating.

## `sources/llvm-project/llvm/test/Transforms/ArgumentPromotion/BPF/lit.local.cfg`
Purpose: BPF-only filter for ArgumentPromotion tests. Config: requires `"BPF"` in `config.root.targets`. Integration/risk: standard target gate.

## `sources/llvm-project/llvm/test/Transforms/ArgumentPromotion/X86/lit.local.cfg`
Purpose: X86-only filter for ArgumentPromotion tests. Config: unsupported unless `"X86"` is registered. Integration/risk: standard gate.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/AArch64/lit.local.cfg`
Purpose: AArch64 AtomicExpand target gate. Config: disables directory unless `"AArch64"` is in `config.root.targets`. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/AMDGPU/lit.local.cfg`
Purpose: AMDGPU AtomicExpand target gate. Config: unsupported unless `"AMDGPU"` exists in root targets. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/ARM/lit.local.cfg`
Purpose: ARM AtomicExpand target gate. Config: unsupported unless `"ARM"` exists in root targets. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/Hexagon/lit.local.cfg`
Purpose: Hexagon AtomicExpand target gate. Config: unsupported unless `"Hexagon"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/LoongArch/lit.local.cfg`
Purpose: LoongArch AtomicExpand local config with explicit IR suffix restriction. Important config: `config.suffixes = [".ll"]`, then checks membership in `set(config.root.targets_to_build.split())` rather than `config.root.targets`. Dependencies/integration: only `.ll` tests are considered, and the suite keys off the raw CMake-style `targets_to_build` string. Risks/study notes: slightly different target source than neighboring configs; useful to note when debugging inconsistent enablement.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/Mips/lit.local.cfg`
Purpose: Mips AtomicExpand target gate. Config: unsupported unless `"Mips"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/PowerPC/lit.local.cfg`
Purpose: PowerPC AtomicExpand target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/RISCV/lit.local.cfg`
Purpose: RISCV AtomicExpand local config with `.ll` suffix narrowing. Config: sets `config.suffixes = [".ll"]`, derives `targets` from `config.root.targets_to_build.split()`, and disables unless `"RISCV"` is present. Dependencies/integration: same mixed use of `targets_to_build` seen in some newer suites. Risks/study notes: target-source inconsistency vs `config.root.targets` may matter if one is normalized differently.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/SPARC/lit.local.cfg`
Purpose: Sparc AtomicExpand target gate. Config: unsupported unless `"Sparc"` is registered. Risks/study notes: capitalization follows LLVM’s `"Sparc"` spelling, not `"SPARC"`.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/X86/lit.local.cfg`
Purpose: X86 AtomicExpand target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/AtomicExpand/Xtensa/lit.local.cfg`
Purpose: Xtensa AtomicExpand target gate. Config: unsupported unless `"Xtensa"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Attributor/AMDGPU/lit.local.cfg`
Purpose: AMDGPU-only filter for Attributor tests. Config: unsupported unless `"AMDGPU"` is in `config.root.targets`. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Attributor/ArgumentPromotion/X86/lit.local.cfg`
Purpose: X86-only filter for Attributor ArgumentPromotion tests. Config: unsupported unless `"X86"` is registered. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Attributor/lit.local.cfg`
Purpose: local Attributor suite customization for FileCheck behavior. Important symbols/config: imports `ToolSubst`, defines `fc = ToolSubst("FileCheck", unresolved="fatal")`, then prepends a substitution mapping FileCheck to `FileCheck --allow-unused-prefixes`. Dependencies/integration: depends on lit’s `llvm.subst` layer; affects all tests under this subtree so they tolerate extra check prefixes. Risks/study notes: broad substitution can mask stale prefixes in tests, but intentionally relaxes maintenance burden for pass output variants.

## `sources/llvm-project/llvm/test/Transforms/CodeExtractor/X86/lit.local.cfg`
Purpose: X86-only filter for CodeExtractor tests. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/AArch64/lit.local.cfg`
Purpose: AArch64 CodeGenPrepare target gate. Config: unsupported unless `"AArch64"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/AMDGPU/lit.local.cfg`
Purpose: AMDGPU CodeGenPrepare target gate. Config: unsupported unless `"AMDGPU"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/ARM/lit.local.cfg`
Purpose: ARM CodeGenPrepare target gate. Config: unsupported unless `"ARM"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/LoongArch/lit.local.cfg`
Purpose: LoongArch CodeGenPrepare target gate. Config: unsupported unless `"LoongArch"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/Mips/lit.local.cfg`
Purpose: Mips CodeGenPrepare target gate. Config: unsupported unless `"Mips"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/NVPTX/lit.local.cfg`
Purpose: NVPTX CodeGenPrepare target gate. Config: unsupported unless `"NVPTX"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/PowerPC/lit.local.cfg`
Purpose: PowerPC CodeGenPrepare target gate. Config: unsupported unless `"PowerPC"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/RISCV/lit.local.cfg`
Purpose: RISCV CodeGenPrepare target gate. Config: unsupported unless `"RISCV"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/SPARC/lit.local.cfg`
Purpose: Sparc CodeGenPrepare target gate. Config: unsupported unless `"Sparc"` is present. Risks/study notes: same LLVM spelling caveat as other Sparc configs.

## `sources/llvm-project/llvm/test/Transforms/CodeGenPrepare/X86/lit.local.cfg`
Purpose: X86 CodeGenPrepare target gate. Config: unsupported unless `"X86"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ConstantHoisting/AArch64/lit.local.cfg`
Purpose: AArch64 ConstantHoisting target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ConstantHoisting/ARM/lit.local.cfg`
Purpose: ARM ConstantHoisting target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ConstantHoisting/PowerPC/lit.local.cfg`
Purpose: PowerPC ConstantHoisting target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ConstantHoisting/RISCV/lit.local.cfg`
Purpose: RISCV ConstantHoisting target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ConstantHoisting/X86/lit.local.cfg`
Purpose: X86 ConstantHoisting target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/DivRemPairs/AMDGPU/lit.local.cfg`
Purpose: AMDGPU DivRemPairs target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/DivRemPairs/Mips/lit.local.cfg`
Purpose: Mips DivRemPairs target gate. Config: unsupported unless `"Mips"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/DivRemPairs/PowerPC/lit.local.cfg`
Purpose: PowerPC DivRemPairs target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/DivRemPairs/X86/lit.local.cfg`
Purpose: X86 DivRemPairs target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/EarlyCSE/AArch64/lit.local.cfg`
Purpose: AArch64 EarlyCSE local config. Config: narrows suffixes to `.ll`, derives `targets` from `targets_to_build`, and disables unless `"AArch64"` is present. Integration/risk: same alternate target-source pattern as some AtomicExpand configs.

## `sources/llvm-project/llvm/test/Transforms/EarlyCSE/AMDGPU/lit.local.cfg`
Purpose: AMDGPU EarlyCSE local config. Config: `.ll`-only suite, uses `targets_to_build`, requires `"AMDGPU"`. Integration/risk: standard aside from target-source choice.

## `sources/llvm-project/llvm/test/Transforms/EarlyCSE/DirectX/lit.local.cfg`
Purpose: DirectX EarlyCSE target gate with `.ll` suffix restriction. Config: `config.suffixes = [".ll"]`; unsupported unless `"DirectX"` is in `config.root.targets`. Integration/risk: slightly mixed gating style but otherwise standard.

## `sources/llvm-project/llvm/test/Transforms/EarlyCSE/PowerPC/lit.local.cfg`
Purpose: intended PowerPC EarlyCSE gate, but the visible logic checks for `"X86"`. Important config: `if not "X86" in config.root.targets: config.unsupported = True`. Integration/risk: this looks like a likely copy-paste error that would incorrectly disable PowerPC tests unless X86 is built; it is the main anomaly in this subset.

## `sources/llvm-project/llvm/test/Transforms/EarlyCSE/X86/lit.local.cfg`
Purpose: X86 EarlyCSE target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ExpandIRInsts/AMDGPU/lit.local.cfg`
Purpose: AMDGPU ExpandIRInsts target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ExpandIRInsts/X86/lit.local.cfg`
Purpose: X86 ExpandIRInsts target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ExpandMemCmp/AArch64/lit.local.cfg`
Purpose: AArch64 ExpandMemCmp target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ExpandMemCmp/X86/lit.local.cfg`
Purpose: X86 ExpandMemCmp target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/GlobalOpt/PowerPC/lit.local.cfg`
Purpose: PowerPC GlobalOpt target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/HardwareLoops/ARM/lit.local.cfg`
Purpose: ARM HardwareLoops target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/HotColdSplit/X86/lit.local.cfg`
Purpose: X86 HotColdSplit target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/IndVarSimplify/AArch64/lit.local.cfg`
Purpose: AArch64 IndVarSimplify target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/IndVarSimplify/AMDGPU/lit.local.cfg`
Purpose: AMDGPU IndVarSimplify target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/IndVarSimplify/ARM/lit.local.cfg`
Purpose: ARM IndVarSimplify target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/IndVarSimplify/NVPTX/lit.local.cfg`
Purpose: NVPTX IndVarSimplify target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/IndVarSimplify/X86/lit.local.cfg`
Purpose: X86 IndVarSimplify target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InferAddressSpaces/AMDGPU/lit.local.cfg`
Purpose: AMDGPU InferAddressSpaces target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InferAddressSpaces/NVPTX/lit.local.cfg`
Purpose: NVPTX InferAddressSpaces target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InferAddressSpaces/SPIRV/lit.local.cfg`
Purpose: SPIRV InferAddressSpaces target gate. Config: unsupported unless `"SPIRV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/AArch64/lit.local.cfg`
Purpose: AArch64 Inline target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/AMDGPU/lit.local.cfg`
Purpose: AMDGPU Inline target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/ARM/lit.local.cfg`
Purpose: ARM Inline target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/LoongArch/lit.local.cfg`
Purpose: LoongArch Inline target gate. Config: unsupported unless `"LoongArch"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/ML/Inputs/interactive_main.py`
Purpose: tiny harness for ML inliner interactive-mode tests. Important symbols: `main(args)` defines nested `Advisor` with toggling `to_return` state; `advice` alternates `0/1` replies, then `interactive_host.run_interactive(args[0], a.advice, args[1:])` drives the session. Dependencies/integration: depends on sibling `interactive_host` module and CLI arguments from the lit test; models deterministic yes/no advice for interactive inlining. Risks/study notes: comment has a typo (“adice”); behavior assumes the caller provides at least one argument and that alternating decisions are sufficient for the test protocol.

## `sources/llvm-project/llvm/test/Transforms/Inline/ML/Inputs/test_output_spec.json`
Purpose: test fixture describing expected ML model output tensors. Important configuration: JSON array with two entries, both reading port `0` of `StatefulPartitionedCall` as `int64_t` shape `[1]`, under logging names `inlining_decision` and `fake_extra_output`. Dependencies/integration: consumed by tests validating output-spec parsing, including tolerance of extra outputs. Risks/study notes: both specs point at the same tensor location, so the file is clearly a parser fixture rather than a semantically realistic model contract.

## `sources/llvm-project/llvm/test/Transforms/Inline/PowerPC/lit.local.cfg`
Purpose: PowerPC Inline target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/RISCV/lit.local.cfg`
Purpose: RISCV Inline target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/SystemZ/lit.local.cfg`
Purpose: SystemZ Inline target gate. Config: unsupported unless `"SystemZ"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/WebAssembly/lit.local.cfg`
Purpose: WebAssembly Inline target gate. Config: unsupported unless `"WebAssembly"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/Inline/X86/lit.local.cfg`
Purpose: X86 Inline target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/AArch64/lit.local.cfg`
Purpose: AArch64 InstCombine target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/AMDGPU/lit.local.cfg`
Purpose: AMDGPU InstCombine target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/ARM/lit.local.cfg`
Purpose: ARM InstCombine target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/Hexagon/lit.local.cfg`
Purpose: Hexagon InstCombine target gate. Config: unsupported unless `"Hexagon"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/NVPTX/lit.local.cfg`
Purpose: NVPTX InstCombine target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/PowerPC/lit.local.cfg`
Purpose: PowerPC InstCombine target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/RISCV/lit.local.cfg`
Purpose: RISCV InstCombine target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/SystemZ/lit.local.cfg`
Purpose: SystemZ InstCombine target gate. Config: unsupported unless `"SystemZ"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/WebAssembly/lit.local.cfg`
Purpose: WebAssembly InstCombine target gate. Config: unsupported unless `"WebAssembly"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstCombine/X86/lit.local.cfg`
Purpose: X86 InstCombine target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstSimplify/AArch64/lit.local.cfg`
Purpose: AArch64 InstSimplify target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstSimplify/ConstProp/AArch64/lit.local.cfg`
Purpose: AArch64 ConstProp/InstSimplify target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstSimplify/ConstProp/AMDGPU/lit.local.cfg`
Purpose: AMDGPU ConstProp/InstSimplify target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InstSimplify/ConstProp/ARM/lit.local.cfg`
Purpose: ARM ConstProp/InstSimplify target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InterleavedAccess/AArch64/lit.local.cfg`
Purpose: AArch64 InterleavedAccess target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InterleavedAccess/ARM/lit.local.cfg`
Purpose: ARM InterleavedAccess target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InterleavedAccess/RISCV/lit.local.cfg`
Purpose: RISCV InterleavedAccess target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/InterleavedAccess/X86/lit.local.cfg`
Purpose: X86 InterleavedAccess target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LICM/AArch64/lit.local.cfg`
Purpose: AArch64 LICM target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LICM/AMDGPU/lit.local.cfg`
Purpose: AMDGPU LICM target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoadStoreVectorizer/AArch64/lit.local.cfg`
Purpose: AArch64 LoadStoreVectorizer target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoadStoreVectorizer/AMDGPU/lit.local.cfg`
Purpose: AMDGPU LoadStoreVectorizer target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoadStoreVectorizer/NVPTX/lit.local.cfg`
Purpose: NVPTX LoadStoreVectorizer target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoadStoreVectorizer/X86/lit.local.cfg`
Purpose: X86 LoadStoreVectorizer target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopDataPrefetch/AArch64/lit.local.cfg`
Purpose: AArch64 LoopDataPrefetch local config. Config: limits suffixes to `.ll` and disables unless `"AArch64"` is in `config.root.targets`. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopDataPrefetch/LoongArch/lit.local.cfg`
Purpose: LoongArch LoopDataPrefetch target gate. Config: unsupported unless `"LoongArch"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopDataPrefetch/PowerPC/lit.local.cfg`
Purpose: PowerPC LoopDataPrefetch target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopDataPrefetch/RISCV/lit.local.cfg`
Purpose: RISCV LoopDataPrefetch target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopIdiom/AArch64/lit.local.cfg`
Purpose: AArch64 LoopIdiom target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopIdiom/AMDGPU/lit.local.cfg`
Purpose: AMDGPU LoopIdiom target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopIdiom/LoongArch/lit.local.cfg`
Purpose: LoongArch LoopIdiom target gate. Config: unsupported unless `"LoongArch"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopIdiom/RISCV/lit.local.cfg`
Purpose: RISCV LoopIdiom target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopIdiom/SPARC/lit.local.cfg`
Purpose: Sparc LoopIdiom target gate. Config: unsupported unless `"Sparc"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopIdiom/SPIRV/lit.local.cfg`
Purpose: SPIRV LoopIdiom target gate. Config: unsupported unless `"SPIRV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopIdiom/X86/lit.local.cfg`
Purpose: X86 LoopIdiom target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopRotate/RISCV/lit.local.cfg`
Purpose: RISCV LoopRotate target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopStrengthReduce/AArch64/lit.local.cfg`
Purpose: AArch64 LoopStrengthReduce local config. Config: `.ll` suffix restriction and `"AArch64"` target check. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopStrengthReduce/AMDGPU/lit.local.cfg`
Purpose: AMDGPU LoopStrengthReduce target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopStrengthReduce/ARM/lit.local.cfg`
Purpose: ARM LoopStrengthReduce target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopStrengthReduce/Mips/lit.local.cfg`
Purpose: Mips LoopStrengthReduce target gate. Config: unsupported unless `"Mips"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopStrengthReduce/NVPTX/lit.local.cfg`
Purpose: NVPTX LoopStrengthReduce target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopStrengthReduce/Power/lit.local.cfg`
Purpose: PowerPC LoopStrengthReduce target gate in a directory named `Power`. Config: unsupported unless `"PowerPC"` is built. Study note: naming mismatch is intentional-looking legacy naming, worth remembering when searching for PowerPC tests.

## `sources/llvm-project/llvm/test/Transforms/LoopStrengthReduce/RISCV/lit.local.cfg`
Purpose: RISCV LoopStrengthReduce target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopStrengthReduce/X86/lit.local.cfg`
Purpose: X86 LoopStrengthReduce target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/AArch64/lit.local.cfg`
Purpose: AArch64 LoopUnroll target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/AMDGPU/lit.local.cfg`
Purpose: AMDGPU LoopUnroll target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/ARM/lit.local.cfg`
Purpose: ARM LoopUnroll target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/Hexagon/lit.local.cfg`
Purpose: Hexagon LoopUnroll target gate. Config: unsupported unless `"Hexagon"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/NVPTX/lit.local.cfg`
Purpose: NVPTX LoopUnroll target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/PowerPC/lit.local.cfg`
Purpose: PowerPC LoopUnroll target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/RISCV/lit.local.cfg`
Purpose: RISCV LoopUnroll local config. Config: `.ll` suffix restriction plus `targets_to_build` membership check for `"RISCV"`. Integration/risk: standard, but uses the alternate target source.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/WebAssembly/lit.local.cfg`
Purpose: WebAssembly LoopUnroll target gate. Config: unsupported unless `"WebAssembly"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopUnroll/X86/lit.local.cfg`
Purpose: X86 LoopUnroll target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/AArch64/lit.local.cfg`
Purpose: AArch64 LoopVectorize local config. Config: `.ll` suffix restriction and `"AArch64"` target check. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/AMDGPU/lit.local.cfg`
Purpose: AMDGPU LoopVectorize target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/ARM/lit.local.cfg`
Purpose: ARM LoopVectorize target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/Hexagon/lit.local.cfg`
Purpose: Hexagon LoopVectorize target gate. Config: unsupported unless `"Hexagon"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/LoongArch/lit.local.cfg`
Purpose: LoongArch LoopVectorize local config. Config: `.ll` suffix restriction and `"LoongArch"` target check. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/PowerPC/lit.local.cfg`
Purpose: PowerPC LoopVectorize target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/RISCV/lit.local.cfg`
Purpose: RISCV LoopVectorize local config. Config: `.ll` suffix restriction and `"RISCV"` target check. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/Sparc/lit.local.cfg`
Purpose: Sparc LoopVectorize target gate. Config: unsupported unless `"Sparc"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/SystemZ/lit.local.cfg`
Purpose: SystemZ LoopVectorize target gate. Config: unsupported unless `"SystemZ"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/VE/lit.local.cfg`
Purpose: VE LoopVectorize target gate with an extra X86 requirement. Config: first disables unless `"X86"` is built, then disables unless `"VE"` is built. Integration/risk: the X86 prerequisite is unusual and likely intentional only if tests depend on host-side X86 behavior; otherwise it reads like another copy-paste hazard worth verifying.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/VPlan/AArch64/lit.local.cfg`
Purpose: AArch64 VPlan LoopVectorize target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/VPlan/PowerPC/lit.local.cfg`
Purpose: PowerPC VPlan LoopVectorize target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/VPlan/RISCV/lit.local.cfg`
Purpose: RISCV VPlan LoopVectorize target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/VPlan/X86/lit.local.cfg`
Purpose: X86 VPlan LoopVectorize target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/VPlan/lit.local.cfg`
Purpose: subtree-wide VPlan gating. Important config: `config.suffixes = [".ll"]` and unsupported unless `'asserts'` is in `config.available_features`. Dependencies/integration: VPlan tests rely on assertion-enabled builds, likely for debug-only verification/output. Risks/study notes: easy to misread failures as missing targets when the real prerequisite is assertions.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/WebAssembly/lit.local.cfg`
Purpose: WebAssembly LoopVectorize target gate. Config: unsupported unless `"WebAssembly"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/X86/lit.local.cfg`
Purpose: X86 LoopVectorize target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/XCore/lit.local.cfg`
Purpose: XCore LoopVectorize target gate. Config: unsupported unless `"XCore"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/blockaddr-import.yaml`
Purpose: ThinLTO summary fixture for LowerTypeTests import behavior involving one type ID and one CFI function def. Important schema: `TypeIdMap.typeid1.TTRes.Kind: AllOnes`, `CfiFunctionDefs: [m]`, empty decl list. Dependencies/integration: YAML is consumed by tests for summary import/parsing rather than normal compilation. Risks/study notes: minimal schema example useful for understanding required keys.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/cfi-direct-call.yaml`
Purpose: LowerTypeTests/CFI summary fixture for direct-call handling. Important schema: one `AllOnes` type ID, three `CfiFunctionDefs`, one external declaration. Integration: exercises promotion/import logic for functions with varying visibility/locality. Risks/study notes: good starter example of the CFI lists without extra `GlobalValueMap` complexity.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/cfi-direct-call1.yaml`
Purpose: similar direct-call CFI fixture with multiple local defs and two declaration styles (`extern_decl`, `extern_weak`). Integration: tests import behavior around external and weak declarations. Risks/study notes: deliberately tiny, so semantics come from the consuming test, not the YAML alone.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/export-icall.yaml`
Purpose: richer LowerTypeTests export summary fixture for indirect-call/type-test metadata. Important schema: `GlobalValueMap` entry `42` references several GUIDs, marks `Live: true`, and carries `TypeTests`; referenced GUID nodes record `Linkage` and liveness, including an `extern_weak`. Integration: exercises exported call graph/type test propagation in ThinLTO summaries. Risks/study notes: GUID comments are essential for readability; without them the file is opaque.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/exported-funcs.yaml`
Purpose: export summary fixture focusing on externally visible/addrtaken functions and aliases. Important schema: root `42` references two addrtaken GUIDs with two type tests; extra nodes model external/internal linkage plus `Aliasee` relationships for `alias1` and `alias2`. Integration: used to validate export decisions and alias handling. Risks/study notes: `alias2` comment says “weak” while `Linkage: 0` is labeled external in nearby entries, so the explanatory comment may deserve scrutiny.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-alias.yaml`
Purpose: import summary fixture for alias-related type test lowering. Important schema: `TypeIdMap.typeid1.TTRes.Kind: AllOnes`, explicit `SizeM1BitWidth: 7`, `WithGlobalValueDeadStripping: false`, and one CFI definition. Integration: tests that alias import logic works with a non-dead-stripping configuration. Risks/study notes: small but demonstrates the global dead-stripping toggle.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-icall.yaml`
Purpose: import summary fixture for indirect-call lowering with multiple type IDs and CFI symbol classes. Important schema: `typeid1` is `AllOnes`, `typeid2` is `Single`, dead stripping disabled, three defs plus external/weak/local decls. Integration: drives importer behavior across several symbol categories. Risks/study notes: includes a `does_not_exist` def name, likely intentional to test robustness against unmatched symbols.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-thinlto-funcs.yaml`
Purpose: minimal fixture for importing ThinLTO CFI function definitions. Important schema: only `CfiFunctionDefs: [f1, f2]`. Integration: parser/import smoke test. Risks/study notes: no type IDs, so it isolates function-list handling.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import-unsat.yaml`
Purpose: fixture for unsatisfiable type-test results. Important schema: `GlobalValueMap` node `42` has `TypeTests: [123]`; `TypeIdMap.typeid1.TTRes.Kind: Unsat`, `SizeM1BitWidth: 0`. Integration: validates import behavior when a type test is known unsatisfiable. Risks/study notes: useful edge-case schema because `Unsat` differs from `AllOnes`/`Single`/bitset encodings.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/import.yaml`
Purpose: comprehensive schema fixture for LowerTypeTests import parsing across all `TTRes.Kind` variants. Important config: shows `AllOnes`, `ByteArray`, `Inline`, and `Single` encodings with fields like `SizeM1BitWidth`, `AlignLog2`, `SizeM1`, `BitMask`, and `InlineBits`. Integration: canonical parser coverage file. Risks/study notes: best study artifact in this subset for understanding the summary schema’s type-test result forms.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/use-typeid1-dead.yaml`
Purpose: dead global-value fixture. Important schema: `GlobalValueMap.42.Live: false`, one type test, `WithGlobalValueDeadStripping: true`. Integration: verifies consumers ignore or specially handle dead globals when stripping is enabled. Risks/study notes: intentionally sparse.

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/use-typeid1-typeid2.yaml`
Purpose: fixture with one live global participating in two type tests. Important schema: `TypeTests` holds both `typeid1` and `typeid2` GUID comments. Integration: exercises multi-typeid association on a single summary node. Risks/study notes: simple relation-only fixture.

## `sources/llvm-project/llvm/test/Transforms/MergeICmps/X86/lit.local.cfg`
Purpose: X86 MergeICmps target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/NaryReassociate/NVPTX/lit.local.cfg`
Purpose: NVPTX NaryReassociate target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PGOProfile/Inputs/remap.map`
Purpose: profile remapping input for PGO tests. Important format: symbolic equivalence lines of form `name <from> <to>` and `type <from> <to>`, mapping mangled names such as `3foo` to `N3foo6detailE`. Dependencies/integration: consumed by profile remapper logic to merge semantically equivalent names across binaries. Risks/study notes: comments explain intent; correctness depends on exact mangled spellings.

## `sources/llvm-project/llvm/test/Transforms/PGOProfile/Inputs/update_memprof_inputs.sh`
Purpose: regeneration script for memory-profile and related PGO test artifacts. Important steps/config: validates `clang` and `llvm-profdata` args, emits several temporary C++ sources, compiles with `-fmemory-profile` and profiling/debug flags, runs binaries with `MEMPROF_OPTIONS`/`LLVM_PROFILE_FILE`, generates `.memprofraw` and `.proftext`, then cleans up. Dependencies/integration: depends on `lld`, profiling-enabled clang, runtime support, `sleep`, and file layout under the script directory; it refreshes checked-in fixtures for memprof, no-column-info, internal-linkage, and loop-unroll scenarios. Risks/study notes: test semantics depend on relative line numbers and optimization choices; the long `sleep(200)` calls make regeneration slow and environment-sensitive.

## `sources/llvm-project/llvm/test/Transforms/PGOProfile/Inputs/update_thinlto_indirect_call_promotion_inputs.sh`
Purpose: regeneration script for ThinLTO indirect-call-promotion PGO inputs. Important steps/config: takes one `clang` path, creates `lib.h`, `lib.cc`, and `main.cc`, sets cleanup via `trap`, builds with `-fprofile-generate=. -O2 -fuse-ld=lld`, then runs `a.out` to produce `thinlto_indirect_call_promotion.profraw`. Dependencies/integration: depends on clang, lld, raw profile runtime, and current-directory management; generates a profile where `global_func` makes two indirect calls, one to an internal callee and one external. Risks/study notes: script is intentionally minimal but assumes working directory changes and cleanup succeed.

## `sources/llvm-project/llvm/test/Transforms/PGOProfile/X86/lit.local.cfg`
Purpose: X86 PGOProfile target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PartiallyInlineLibCalls/X86/lit.local.cfg`
Purpose: X86 PartiallyInlineLibCalls target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PhaseOrdering/AArch64/lit.local.cfg`
Purpose: AArch64 PhaseOrdering target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PhaseOrdering/AMDGPU/lit.local.cfg`
Purpose: AMDGPU PhaseOrdering target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PhaseOrdering/ARM/lit.local.cfg`
Purpose: ARM PhaseOrdering target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PhaseOrdering/RISCV/lit.local.cfg`
Purpose: RISCV PhaseOrdering target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PhaseOrdering/SystemZ/lit.local.cfg`
Purpose: SystemZ PhaseOrdering target gate. Config: unsupported unless `"SystemZ"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PhaseOrdering/X86/lit.local.cfg`
Purpose: X86 PhaseOrdering target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PreISelIntrinsicLowering/AArch64/lit.local.cfg`
Purpose: AArch64 PreISelIntrinsicLowering target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PreISelIntrinsicLowering/AMDGPU/lit.local.cfg`
Purpose: AMDGPU PreISelIntrinsicLowering target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PreISelIntrinsicLowering/PowerPC/lit.local.cfg`
Purpose: PowerPC PreISelIntrinsicLowering target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PreISelIntrinsicLowering/RISCV/lit.local.cfg`
Purpose: RISCV PreISelIntrinsicLowering target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/PreISelIntrinsicLowering/X86/lit.local.cfg`
Purpose: X86 PreISelIntrinsicLowering target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/RewriteStatepointsForGC/X86/lit.local.cfg`
Purpose: X86 RewriteStatepointsForGC target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/AArch64/lit.local.cfg`
Purpose: AArch64 SLPVectorizer target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/AMDGPU/lit.local.cfg`
Purpose: AMDGPU SLPVectorizer target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/ARM/lit.local.cfg`
Purpose: ARM SLPVectorizer target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/NVPTX/lit.local.cfg`
Purpose: NVPTX SLPVectorizer target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/PowerPC/lit.local.cfg`
Purpose: PowerPC SLPVectorizer target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/RISCV/lit.local.cfg`
Purpose: RISCV SLPVectorizer target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/SystemZ/lit.local.cfg`
Purpose: SystemZ SLPVectorizer target gate. Config: unsupported unless `"SystemZ"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/VE/lit.local.cfg`
Purpose: VE SLPVectorizer target gate with an extra X86 dependency. Config: disables unless `"X86"` is present and unless `"VE"` is present. Risks/study notes: like the LoopVectorize/VE config, the X86 prerequisite is unusual and should be treated as a possible intentional host restriction or a copy-paste anomaly.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/WebAssembly/lit.local.cfg`
Purpose: WebAssembly SLPVectorizer target gate. Config: unsupported unless `"WebAssembly"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/X86/lit.local.cfg`
Purpose: X86 SLPVectorizer target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SLPVectorizer/XCore/lit.local.cfg`
Purpose: XCore SLPVectorizer target gate. Config: unsupported unless `"XCore"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SafeStack/AArch64/lit.local.cfg`
Purpose: AArch64 SafeStack target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SafeStack/ARM/lit.local.cfg`
Purpose: ARM SafeStack target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SafeStack/NVPTX/lit.local.cfg`
Purpose: NVPTX SafeStack target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SafeStack/SPARC/lit.local.cfg`
Purpose: Sparc SafeStack target gate. Config: unsupported unless `"Sparc"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SafeStack/X86/lit.local.cfg`
Purpose: X86 SafeStack target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SampleProfile/Inputs/remap.map`
Purpose: profile remapping input for SampleProfile tests, structurally matching the PGO remap fixture. Important format: `name` and `type` mappings over mangled names with comments documenting semantic equivalence. Integration: validates sample-profile remapping logic. Risks/study notes: duplicated content suggests both profile pipelines share remapper expectations.

## `sources/llvm-project/llvm/test/Transforms/SandboxVectorizer/AMDGPU/lit.local.cfg`
Purpose: AMDGPU SandboxVectorizer target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SandboxVectorizer/X86/lit.local.cfg`
Purpose: X86 SandboxVectorizer target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ScalarizeMaskedMemIntrin/AArch64/lit.local.cfg`
Purpose: AArch64 ScalarizeMaskedMemIntrin target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ScalarizeMaskedMemIntrin/AMDGPU/lit.local.cfg`
Purpose: AMDGPU ScalarizeMaskedMemIntrin target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SeparateConstOffsetFromGEP/AArch64/lit.local.cfg`
Purpose: AArch64 SeparateConstOffsetFromGEP target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SeparateConstOffsetFromGEP/AMDGPU/lit.local.cfg`
Purpose: AMDGPU SeparateConstOffsetFromGEP target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SeparateConstOffsetFromGEP/NVPTX/lit.local.cfg`
Purpose: NVPTX SeparateConstOffsetFromGEP target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SeparateConstOffsetFromGEP/RISCV/lit.local.cfg`
Purpose: RISCV SeparateConstOffsetFromGEP target gate. Config: unsupported unless `"RISCV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimpleLoopUnswitch/AMDGPU/lit.local.cfg`
Purpose: AMDGPU SimpleLoopUnswitch target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimpleLoopUnswitch/ARM/lit.local.cfg`
Purpose: ARM SimpleLoopUnswitch target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/AArch64/lit.local.cfg`
Purpose: AArch64 SimplifyCFG local config. Config: `.ll` suffix restriction, `targets_to_build` parsing, requires `"AArch64"`. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/AMDGPU/lit.local.cfg`
Purpose: AMDGPU SimplifyCFG target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/ARM/lit.local.cfg`
Purpose: ARM SimplifyCFG local config. Config: `.ll` suffix restriction, `targets_to_build` parsing, requires `"ARM"`. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/Hexagon/lit.local.cfg`
Purpose: Hexagon SimplifyCFG local config. Config: `.ll` suffix restriction, `targets_to_build` parsing, requires `"Hexagon"`. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/Mips/lit.local.cfg`
Purpose: Mips SimplifyCFG local config. Config: `.ll` suffix restriction, `targets_to_build` parsing, requires `"Mips"`. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/PowerPC/lit.local.cfg`
Purpose: PowerPC SimplifyCFG target gate. Config: unsupported unless `"PowerPC"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/RISCV/lit.local.cfg`
Purpose: RISCV SimplifyCFG local config. Config: `.ll` suffix restriction, `targets_to_build` parsing, requires `"RISCV"`. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/SPARC/lit.local.cfg`
Purpose: Sparc SimplifyCFG target gate. Config: unsupported unless `"Sparc"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/SimplifyCFG/X86/lit.local.cfg`
Purpose: X86 SimplifyCFG target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/StraightLineStrengthReduce/AMDGPU/lit.local.cfg`
Purpose: AMDGPU StraightLineStrengthReduce target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/StraightLineStrengthReduce/NVPTX/lit.local.cfg`
Purpose: NVPTX StraightLineStrengthReduce target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/StraightLineStrengthReduce/X86/lit.local.cfg`
Purpose: X86 StraightLineStrengthReduce target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/StructurizeCFG/AMDGPU/lit.local.cfg`
Purpose: AMDGPU StructurizeCFG target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/ThinLTOBitcodeWriter/x86/lit.local.cfg`
Purpose: X86 ThinLTOBitcodeWriter target gate. Config: unsupported unless `"X86"` is built. Study note: directory name is lowercase `x86`, but the target string remains canonical `"X86"`.

## `sources/llvm-project/llvm/test/Transforms/TypePromotion/AArch64/lit.local.cfg`
Purpose: AArch64 TypePromotion target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/TypePromotion/ARM/lit.local.cfg`
Purpose: ARM TypePromotion target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/VectorCombine/AArch64/lit.local.cfg`
Purpose: AArch64 VectorCombine target gate. Config: unsupported unless `"AArch64"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/VectorCombine/AMDGPU/lit.local.cfg`
Purpose: AMDGPU VectorCombine target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/VectorCombine/Hexagon/lit.local.cfg`
Purpose: Hexagon VectorCombine target gate. Config: unsupported unless `"Hexagon"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/VectorCombine/LoongArch/lit.local.cfg`
Purpose: LoongArch VectorCombine local config. Config: `.ll` suffix restriction and `"LoongArch"` target check. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/VectorCombine/PowerPC/lit.local.cfg`
Purpose: PowerPC VectorCombine target gate. Config: `if 'PowerPC' not in config.root.targets`; functionally standard, just written with reversed membership style. Integration/risk: low.

## `sources/llvm-project/llvm/test/Transforms/VectorCombine/RISCV/lit.local.cfg`
Purpose: RISCV VectorCombine local config. Config: `.ll` suffix restriction and `"RISCV"` target check. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/VectorCombine/SPIRV/lit.local.cfg`
Purpose: SPIRV VectorCombine target gate. Config: unsupported unless `"SPIRV"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/VectorCombine/X86/lit.local.cfg`
Purpose: X86 VectorCombine target gate. Config: unsupported unless `"X86"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/export.yaml`
Purpose: WholeProgramDevirt export summary fixture with several virtual call result categories. Important schema: a live `GlobalValueMap` node records `TypeTestAssumeVCalls`, `TypeCheckedLoadVCalls`, `TypeTestAssumeConstVCalls`, and `TypeCheckedLoadConstVCalls`, each carrying GUIDs/offsets or `VFunc`+`Args`. Integration: exercises export-side encoding of devirtualization opportunities, including const-prop argument tuples. Risks/study notes: compact but high-value for understanding the summary format.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-branch-funnel.yaml`
Purpose: import fixture for branch-funnel WPD results. Important schema: `TypeIdMap.typeid1.WPDRes.0.Kind: BranchFunnel` and `typeid2.WPDRes.8.Kind: BranchFunnel`. Integration: parser/transform coverage for branch-funnel decisions keyed by vtable offset. Risks/study notes: minimal example.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-indir.yaml`
Purpose: rich import fixture for indirect WPD decisions and per-argument result maps. Important schema: `GlobalValueMap` entries with `ImportType`, `NoRenameOnPromotion`, various virtual-call lists, plus `TypeIdMap.typeid1.WPDRes` offsets `0` and `4`, where offset `4` has `ResByArg` cases mapping argument tuples to `UniformRetVal` infos. Integration: stresses importer parsing for indirect-call devirt plus promotion policy flags. Risks/study notes: best single schema example for WPD import structure in this subset.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-single-impl.yaml`
Purpose: import fixture for `SingleImpl` WPD decisions. Important schema: two type IDs map offsets to `Kind: SingleImpl` with `SingleImplName`. Integration: validates direct single-implementation devirtualization import. Risks/study notes: deliberately simple.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-uniform-ret-val.yaml`
Purpose: import fixture for `UniformRetVal` indirect WPD results. Important schema: each type ID maps one offset to `Kind: Indir` with `ResByArg.1.Kind: UniformRetVal`, `Info: 42`. Integration: parser/transform coverage for value-propagating devirt results. Risks/study notes: same shape is reused across several fixtures with different `Kind`s.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-unique-ret-val0.yaml`
Purpose: import fixture for `UniqueRetVal` result variant `Info: 0`. Important schema: `typeid2` offset `8` -> `Indir` -> `ResByArg.3.Kind: UniqueRetVal`. Integration: tests one branch of unique-return-value encoding. Risks/study notes: paired with the next file to distinguish return slots.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-unique-ret-val1.yaml`
Purpose: same as the previous fixture but with `Info: 1`. Integration: validates that importer preserves alternate unique-return-value indices. Risks/study notes: useful A/B pair for regression tests.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-vcp-branch-funnel.yaml`
Purpose: import fixture mixing `BranchFunnel` and `VirtualConstProp`. Important schema: each type ID offset has `Kind: BranchFunnel` and `ResByArg` entries with `Kind: VirtualConstProp`, plus `Info`, `Byte`, and `Bit`. Integration: tests combined branch-funnel and virtual constant propagation encoding. Risks/study notes: byte/bit fields are the key schema detail here.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-vcp.yaml`
Purpose: import fixture for pure indirect virtual constant propagation. Important schema: same `VirtualConstProp` payload shape as above, but parent `Kind: Indir`. Integration: validates non-branch-funnel VCP import paths. Risks/study notes: easiest comparison file against `import-vcp-branch-funnel.yaml`.

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/unique-retval-same-vtable.yaml`
Purpose: WPD fixture for multiple slots on the same vtable yielding the same unique return value. Important schema: type ID `_ZTS1C` has offsets `16` and `24`, both `Indir` with empty-string `ResByArg` key and `UniqueRetVal Info: 1`. Integration: covers deduplication/coexistence of same-result entries across offsets. Risks/study notes: the empty-string argument key is meaningful and easy to miss.

## `sources/llvm-project/llvm/test/Unit/CMakeLists.txt`
Purpose: CMake entry for the LLVM unit-test lit suite. Important config: `add_lit_testsuite(check-llvm-unit ...)` points at `${CMAKE_CURRENT_BINARY_DIR}`, excludes from `check-all`, and depends on `UnitTests`. Dependencies/integration: wires CMake/ninja targets so GoogleTest binaries under `unittests` can be run via lit. Risks/study notes: deliberately minimal; any unit-suite behavior is in the Python configs, not here.

## `sources/llvm-project/llvm/test/Unit/lit.cfg.py`
Purpose: main lit config for LLVM unit tests. Important symbols/config: uses `lit.formats.GoogleTest(config.llvm_build_mode, "Tests", run_under=config.gtest_run_under)`, sets source/exec root to `${llvm_obj_root}/unittests`, propagates `TMP`, `TEMP`, `HOME`, sanitizer env vars, and on Windows prepends `config.shlibdir` to `PATH` and forwards `SYSTEMDRIVE`. Dependencies/integration: depends on site config values and lit’s GoogleTest runner; this is the bridge between built unit-test binaries and the common test harness. Risks/study notes: visible code uses `sys.platform` but does not import `sys` here, implying it relies on site config import state or is a latent bug in isolation.

## `sources/llvm-project/llvm/test/Unit/lit.site.cfg.py.in`
Purpose: CMake template generating the site-specific unit-test lit config. Important config: fills in source/build/tool/shlib paths, build mode, and `LLVM_GTEST_RUN_UNDER`, then calls `lit_config.load_config` on `test/Unit/lit.cfg.py`. Dependencies/integration: generated during configuration and consumed by lit; it provides the concrete paths the generic unit config needs. Risks/study notes: small but essential bootstrap layer.

## `sources/llvm-project/llvm/test/Verifier/AMDGPU/lit.local.cfg`
Purpose: AMDGPU Verifier target gate. Config: unsupported unless `"AMDGPU"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Verifier/ARM/lit.local.cfg`
Purpose: ARM Verifier target gate. Config: unsupported unless `"ARM"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Verifier/LoongArch/lit.local.cfg`
Purpose: LoongArch Verifier target gate. Config: unsupported unless `"LoongArch"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Verifier/Mips/lit.local.cfg`
Purpose: Mips Verifier target gate. Config: unsupported unless `"Mips"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Verifier/NVPTX/lit.local.cfg`
Purpose: NVPTX Verifier target gate. Config: unsupported unless `"NVPTX"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/Verifier/SystemZ/lit.local.cfg`
Purpose: SystemZ Verifier target gate. Config: unsupported unless `"SystemZ"` is built. Integration/risk: standard.

## `sources/llvm-project/llvm/test/lit.cfg.py`
Purpose: the main LLVM lit suite configuration. Important symbols/config: sets `config.name = "LLVM"`, chooses `ShTest` with optional internal shell and `extra_substitutions` for profcheck, defines default suffixes/excludes, wires PATH and other environment variables via `llvm_config`, populates tool substitutions for a large set of LLVM binaries, computes platform-specific features (`llvm-64-bits`, byte order, `plugins`, `debug_frame`, `thread_support`, `ptxas-*`, `ld_plugin`, `host-unwind-supports-jit`, etc.), and conditionally installs update-test plugins. Dependencies/integration: central integration layer for almost every LLVM regression test; it depends on `lit`, `lit.llvm`, configured paths from the site file, host tools, and platform probes through `subprocess`. Risks/study notes: this file is policy-heavy and has many side effects; subtle environment or feature-detection drift can disable whole test families, and profcheck mode adds especially broad exclusions/substitutions.

## `sources/llvm-project/llvm/test/lit.site.cfg.py.in`
Purpose: CMake template generating the site-specific top-level LLVM lit config. Important config: materializes dozens of build variables including triples, source/build roots, tools/libs/plugin directories, enabled targets, sanitizer/backtrace/thread/plugin flags, model-generation flags, CAS/OpenCSD support, then calls `lit.llvm.initialize` and loads `test/lit.cfg.py`. Dependencies/integration: this is the concrete handoff from CMake configuration to lit runtime. Risks/study notes: almost all per-test gating in the suite ultimately depends on these values being correctly substituted.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/lit.local.cfg`
Purpose: local lit config for tests of the update-test-check scripts themselves. Important symbols/config: defines `add_update_script_substitution`, forces `ShTest(execute_external=False)`, restricts suffixes to `.test`, conditionally detects `llc`, `opt`, `llvm-mca`, `split-file`, and `llvm-mc` in `config.llvm_tools_dir`, adds feature flags like `llc-binary`/`opt-binary`, and injects `%update_*` substitutions with `--version=1` defaults. Dependencies/integration: ties script tests to the actual built tool binaries and the Python update scripts under `utils/`. Risks/study notes: heavy reliance on filesystem presence means misbuilt tool directories quietly change supported coverage.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_analyze_test_checks/lit.local.cfg`
Purpose: gating for `update_analyze_test_checks` tests. Config: unsupported unless `"opt-binary"` is in `config.available_features`. Integration/risk: ensures the tested script has the required backend binary.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_givaluetracking_test_checks/lit.local.cfg`
Purpose: gating for `update_givaluetracking_test_checks` tests. Config: unsupported unless `"llc-binary"` is available. Integration/risk: standard capability gate.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_llc_test_checks/Inputs/amdgpu_function_alt.s`
Purpose: AMDGPU assembly input for `update_llc_test_checks.py` tests. Important content: PAL-targeted function `sample` with metadata sections (`.amdgcn_target`, `.amd_amdgpu_isa`, YAML-like `.amdgpu_pal_metadata`) and a simple instruction body. Dependencies/integration: used to verify the updater handles alternative AMDGPU function/metadata layouts. Risks/study notes: metadata formatting is part of the test surface, not incidental text.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_llc_test_checks/Inputs/amdgpu_no_merge_comments-O0.s`
Purpose: O0 AMDGPU assembly fixture for update-llc tests. Important content: function `main` with inline comments, duplicated implicit-def comments, `.AMDGPU.config`/`.AMDGPU.csdata` sections, and codegen stats comments. Integration: tests comment-merging and output parsing stability at unoptimized codegen. Risks/study notes: comment structure is the point; updater regressions often show up here first.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_llc_test_checks/Inputs/amdgpu_no_merge_comments-O3.s`
Purpose: O3 counterpart to the previous AMDGPU assembly fixture. Important content: optimized instruction encodings/comments and different code-length metadata while preserving similar section structure. Integration: lets updater tests compare parsing under optimization-induced comment reduction. Risks/study notes: paired diff against the O0 file is likely what matters.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_llc_test_checks/lit.local.cfg`
Purpose: gating for `update_llc_test_checks` tests. Config: unsupported unless `"llc-binary"` is present. Integration/risk: standard.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu-templates.s`
Purpose: assembly template input for `update_mc_test_checks.py`. Important content: explicit `RUN:` with `llvm-mc`, template comment blocks (`INSTS`, `SRC32`, `OPS32`), and one checked instruction `v_bfrev_b32`. Integration: validates that the updater respects templated/commented source layouts while generating checks. Risks/study notes: comments are part of the semantic fixture, not just documentation.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm.s`
Purpose: basic AMDGPU assembly input for MC updater tests. Important content: `RUN:` invokes `llvm-mc -show-encoding`; body includes `v_bfrev_b32` and `ds_swizzle_b32 ... swizzle(BITMASK_PERM, "01pip")`. Integration: covers ordinary encoding output and a more exotic operand syntax. Risks/study notes: the swizzle syntax is likely the parsing stress point.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm_err.s`
Purpose: AMDGPU MC updater error-path fixture. Important content: two `RUN:` lines use `not llvm-mc` with different flags; first instruction is invalid (`v299`), second is valid. Integration: checks that updater handles diagnostics and mixed valid/invalid lines correctly. Risks/study notes: ordering matters because the first error should dominate expected output generation.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm_sort.s`
Purpose: AMDGPU MC updater fixture for deterministic sorting/unique check emission. Important content: two similar instructions differing only in destination register order. Integration: verifies stable output ordering. Risks/study notes: intentionally tiny.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm_sort_with_comment.s`
Purpose: comment-preservation/sorting fixture for MC updater tests. Important content: repeated instructions interleaved with inline and standalone comments A/B/C. Integration: checks that sorting/dedup logic does not lose or misassociate comments. Risks/study notes: comment placement is the real test surface.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/amdgpu_asm_unique.s`
Purpose: deduplication fixture for MC updater tests. Important content: repeated identical instruction plus repeated comment text. Integration: validates uniqueness heuristics for generated checks. Risks/study notes: repeated comments may expose unstable dedup behavior.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/Inputs/riscv_show_inst.s`
Purpose: RISC-V MC updater fixture using `-show-inst`. Important content: one `add a0, a1, a2` under `llvm-mc -triple=riscv32 -mattr=+experimental-y -show-encoding -show-inst`. Integration: ensures updater handles both encoding and printed-inst output. Risks/study notes: relies on an experimental feature flag.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mc_test_checks/lit.local.cfg`
Purpose: platform gate for MC updater tests. Config: imports `platform` and marks the subtree unsupported on Windows. Dependencies/integration: avoids platform-specific quoting/path issues in these script tests. Risks/study notes: binary capability is checked elsewhere; this file is purely OS gating.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_mir_test_checks/lit.local.cfg`
Purpose: gating for MIR updater tests. Config: unsupported unless `"llc-binary"` is available. Integration/risk: standard.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_test_body/lit.local.cfg`
Purpose: platform gate for `update_test_body` tests. Config: unsupported on Windows. Integration/risk: same motivation as MC updater OS gating.

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/update_test_checks/lit.local.cfg`
Purpose: gating for generic `update_test_checks` tests. Config: unsupported unless `"opt-binary"` is available. Integration/risk: standard capability gate.

## `sources/llvm-project/llvm/test/tools/dsymutil/AArch64/dummy-debug-map-arm64.map`
Purpose: synthetic debug-map YAML for dsymutil AArch64 tests. Important schema: top-level `triple: 'arm64-apple-darwin'`, object list with filenames `1.o`/`2.o`/`3.o`, and symbol records carrying `sym`, `objAddr`, `binAddr`, and `size`. Dependencies/integration: used where exact object contents are secondary and dsymutil only needs a plausible debug map. Risks/study notes: comments explicitly note dsymutil tolerates missing objects/symbols, so this is intentionally partial.

## `sources/llvm-project/llvm/test/tools/dsymutil/AArch64/inlined-low_pc.c`
Purpose: dsymutil regression test source for inlined-subroutine `DW_AT_low_pc` handling on arm64. Important content: tiny `foo`/`bar` C program plus `RUN:` lines invoking dsymutil with both `classic` and `parallel` linkers and checking dwarfdump output for `bar` and its inlined `foo` sharing low PC `0x10040`. Dependencies/integration: depends on the dummy debug map and prebuilt inputs under `Inputs/inlined-low_pc`. Risks/study notes: this is mostly a test script with embedded source; the check guards against incorrect inline range emission.

## `sources/llvm-project/llvm/test/tools/dsymutil/AArch64/lit.local.cfg`
Purpose: local dsymutil config for AArch64 tests. Important config: requires `"AArch64"` target support, sets `LSAN_OPTIONS` suppressions when sanitizers are enabled, and limits suffixes to `.test`, `.cpp`, `.c`. Dependencies/integration: relies on `os` from the surrounding lit context and a local `suppressions.txt`. Risks/study notes: sanitizer-specific environment mutation can affect debugging of unrelated failures in this subtree.

## `sources/llvm-project/llvm/test/tools/dsymutil/ARM/dummy-debug-map.map`
Purpose: synthetic debug-map YAML for ARM dsymutil tests. Important schema: `triple: 'armv7-apple-darwin'`, one object `1.o`, symbol `_bar` with object/binary addresses and size. Integration: minimal input for ARM-specific dsymutil regressions. Risks/study notes: intentionally sparse; more symbols can be appended as comments describe.

## `sources/llvm-project/llvm/test/tools/dsymutil/ARM/lit.local.cfg`
Purpose: local dsymutil config for ARM tests. Important config: requires `"ARM"` support, injects `LSAN_OPTIONS` suppressions under sanitizers, and sets suffixes to `.test`, `.cpp`, `.c`. Integration/risk: same pattern as the AArch64 subtree.

## `sources/llvm-project/llvm/test/tools/dsymutil/ARM/scattered.c`
Purpose: dsymutil regression test for ARM scattered relocation handling. Important content: `RUN:` lines invoke dsymutil with classic and parallel linkers against `dummy-debug-map.map` and `Inputs/scattered-reloc/`; source defines `int bar = 42;` and FileCheck expectations target a `DW_TAG_variable` with `DW_OP_addr 0x10010`. Dependencies/integration: relies on companion assembly inputs to model scattered relocations. Risks/study notes: the visible CHECK lines are oddly formatted in the prompt, but intent is still clear.

## `sources/llvm-project/llvm/test/tools/dsymutil/ARM/thumb.c`
Purpose: dsymutil regression test for ARM Thumb binaries/debug info. Important content: empty `start()` function, build recipe comments, and `RUN:` lines covering both implicit arch detection and explicit `-arch armv7m` with classic and parallel linkers; checks ensure source/file/function names survive. Dependencies/integration: uses prebuilt `thumb.armv7m` input. Risks/study notes: validates dsymutil’s architecture selection for non-default ARM sub-arches.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/accel-imported-declaration.cpp`
Purpose: source used to build a Mach-O input testing dsymutil accelerator tables and imported declarations. Important symbols: nested namespaces `A::B::C`, namespace alias `A::C`, `using` directives, variable `a`, and `main` returning `A::a`. Dependencies/integration: comments record exact macOS compilation/link procedure and the need to strip absolute OSO paths. Risks/study notes: source is ordinary C++, but namespace alias/import structure is the semantic test payload.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/allow-disallow/empty.yaml`
Purpose: minimal dsymutil allow/disallow filter fixture. Important schema: empty `objects:` list. Integration: baseline case for filtering logic when no objects exist. Risks/study notes: intentionally degenerate.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/allow-disallow/one.yaml`
Purpose: dsymutil filter fixture with one object path. Important schema: single filename `/private/tmp/allow-disallow/1.o`. Integration: exercises allow/disallow matching against one candidate. Risks/study notes: uses absolute Darwin-style path text.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/allow-disallow/two.yaml`
Purpose: dsymutil filter fixture with two object paths. Important schema: filenames `/private/tmp/allow-disallow/1.o` and `/private/tmp/allow-disallow/3.o`. Integration: supports matching behavior with multiple candidates. Risks/study notes: deliberately skips `2.o`, likely to probe partial filters.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/asm-line-tables.s`
Purpose: tiny assembly input for dsymutil line-table tests. Important symbols: `_foo` and `start`, with a branch from `start` to `_foo`. Integration: likely used to generate simple DWARF/line-table artifacts where instruction layout is trivial. Risks/study notes: no explicit debug directives here, so its role is as a build input rather than a standalone test.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/bar-relink-variant.dylib.dSYM/Contents/Resources/Relocations/aarch64/bar-relink-variant.dylib.yml`
Purpose: relocation-map fixture for relinking a variant `bar` dylib dsym bundle on arm64. Important schema: `triple`, `binary-path`, and relocation entries with `offset`, `size`, `symName`, object/binary addresses, and symbol sizes. Integration: feeds dsymutil relink tests that compare relocation-driven symbol resolution across binary variants. Risks/study notes: symbol sizes/addresses are part of the golden ABI-like contract.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/bar-relink.dylib.dSYM/Contents/Resources/Relocations/aarch64/bar-relink.dylib.yml`
Purpose: base relocation-map fixture for `bar-relink.dylib` on arm64. Important schema: same relocation fields as the variant file, but symbol addresses differ. Integration: paired with the variant to test relink behavior against changed binary layouts. Risks/study notes: small address deltas are likely the exact regression surface.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/basic1.c`
Purpose: primary source used to generate several canonical dsymutil test binaries. Important content: `main` calling external `foo(argc)` plus extensive comments documenting build recipes for normal, LTO, archive, and remarks builds. Dependencies/integration: serves as reproducible provenance for many checked-in Mach-O/object fixtures. Risks/study notes: comments are more important than the source body; they encode the artifact-generation contract.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/basic2.c`
Purpose: companion dsymutil input source providing globals, statics, and a noinline function. Important symbols: `baz`, `private_int`, `unused_data`, `unused1`, `inc`, and `foo(int)` that uses external `bar` and volatile `val`. Integration: compiled into multiple dsymutil fixtures, including a custom line-table variant mentioned in comments. Risks/study notes: mixes dead and live entities, which is useful for strip/dead-code/debug-map coverage.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/basic3.c`
Purpose: third companion dsymutil input source. Important symbols: global `volatile int val`, `unused2`, static `inc`, and noinline `bar(int)` that may recurse back through external `foo`. Integration: pairs with `basic1.c/basic2.c` to create linked binaries with cross-TU call relationships. Risks/study notes: simple control flow but enough to exercise cross-unit references.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/empty-CU.s`
Purpose: hand-written malformed/minimal DWARF assembly fixture with effectively empty compile units. Important content: raw `__debug_info` and `__debug_abbrev` sections encoding tiny CUs and a compile-unit abbrev. Integration: used to ensure dsymutil tolerates empty/degenerate DWARF units. Risks/study notes: low-level byte encodings are intentional test data, not meant for readability.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/fat-test.c`
Purpose: source for multi-architecture Mach-O/fat-binary dsymutil fixtures. Important content: preprocessor branches define different globals per architecture (`x86_64h_var`, `arm64_var`, etc.), with comments documenting `clang`, `libtool`, and `lipo` commands to build fat objects or dylibs. Dependencies/integration: ensures each slice can be identified in tests. Risks/study notes: architecture macros themselves are the payload.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/foo-relink-variant.dylib.dSYM/Contents/Resources/Relocations/aarch64/foo-relink-variant.dylib.yml`
Purpose: arm64 relocation fixture for a variant `foo` dylib dSYM bundle. Important schema: relocations reference `_foo` and `_altfoo` with variant-specific binary addresses and sizes. Integration: paired comparison input for dsymutil relink tests. Risks/study notes: absence of `_foo_unused` here is likely deliberate relative to the base file.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/foo-relink.dylib.dSYM/Contents/Resources/Relocations/aarch64/foo-relink.dylib.yml`
Purpose: base arm64 relocation fixture for `foo-relink.dylib`. Important schema: relocations include `_foo`, `_foo_unused`, and `_altfoo`, each with fixed address/size metadata. Integration: reference case for relink/regression tests. Risks/study notes: contrasts with the variant file to test symbol addition/removal and address movement.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/frame.c`
Purpose: small C source for frame/unwind-related dsymutil fixtures. Important symbols: `bar` takes a local `var` and passes its address to `foo`; `baz` wraps `bar`. Integration: provides stack-frame-rich debug info with minimal code. Risks/study notes: local-address escape is likely why this source exists.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/invalid.s`
Purpose: intentionally corrupted Mach-O+DWARF assembly fixture. Important content: comments state `DW_AT_low_pc` was modified to exceed `DW_AT_high_pc`; the file includes full text, line tables, Apple accelerator tables, and debug info for `g` and `main`. Integration: used to verify dsymutil’s handling of invalid ranges and malformed DWARF metadata. Risks/study notes: one of the most ABI/tooling-relevant fixtures here; small changes to raw encodings would defeat the regression.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/main.yaml`
Purpose: large reduced Mach-O YAML fixture derived from a Swift binary with reflection metadata trimmed. Important schema: full `!mach-o` description with file header, load commands, link-edit tables, symbol list, and string table including many Swift mangled names and metadata symbols. Dependencies/integration: feeds dsymutil/object-tooling tests that need a structured Mach-O without shipping a binary blob. Risks/study notes: reduction comments explain provenance; this is dense, format-sensitive tooling input rather than human-authored source.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/odr-uniquing-DW_AT_name-conflict/lib1.cpp`
Purpose: source for dsymutil ODR-uniquing tests involving conflicting `DW_AT_name` data. Important symbols: weak `lib1_internal()` instantiates `Foo{}.func<decltype([]{})>()`. Dependencies/integration: paired with identical-looking `lib2.cpp` to create same-named weak entities in different TUs. Risks/study notes: lambda template instantiation is likely the debug-name conflict trigger.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/odr-uniquing-DW_AT_name-conflict/lib1.h`
Purpose: shared header for the ODR-uniquing fixture. Important symbols: `struct Foo { template<typename T> void func() {} };`. Integration: ensures both translation units instantiate the same templated member with distinct lambdas. Risks/study notes: tiny but necessary to create equivalent declarations across files.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/odr-uniquing-DW_AT_name-conflict/lib2.cpp`
Purpose: second TU for the ODR-uniquing/name-conflict fixture. Important content: same weak `lib1_internal()` body as `lib1.cpp`. Integration: creates duplicate weak definitions with similar debug info for dsymutil to merge/uniquify. Risks/study notes: intentional duplication is the test.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/odr-uniquing-DW_AT_name-conflict/main.cpp`
Purpose: entry TU for the ODR-uniquing fixture. Important symbols: weak declaration `lib1_internal()`, `main()` calls it and then `__builtin_debugtrap()`. Integration: links the duplicated weak symbol into an executable where debug info can be inspected after dsymutil processing. Risks/study notes: `debugtrap` likely helps halt under debugger-based investigation or preserve a recognizable call site.
