## `sources/llvm-project/llvm/test/CodeGen/NVPTX/surf-tex.py`
Python IR generator for NVPTX surface/texture tests; it prints LLVM IR plus `CHECK` lines, writes a generated intrinsic/instruction list, and optionally verifies coverage against `IntrinsicsNVVM.td` and `NVPTXIntrinsics.td`. Key helpers normalize PTX/LLVM types and operand shapes (`get_llvm_geom`, `get_ptx_reg`, `get_*_access`), while `gen_suld_tests`, `gen_sust_tests`, `gen_tex_tests`, and `gen_tld4_tests` enumerate supported combinations with explicit skips for missing intrinsics/features. Integration is with `llc`, `ptxas`, FileCheck, and NVVM metadata; the main risk is combinatorial logic drift versus TableGen/PTX evolution, partly mitigated by the disabled `--verify` mode and the hardcoded FIXME exception lists.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx60-sm70.py`
Thin test driver for PTX 6.0 on `sm_70`; it delegates all generation to `wmma.main()` and relies on RUN lines to select `M16N16` support while asserting absence of newer geometry/int/MMA/alt-float/ldmatrix features. Its only real dependency is the sibling `wmma.py`; risk is almost entirely in the shared generator, not this wrapper.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx61-sm70.py`
Same wrapper pattern as other WMMA entrypoints, but configured for PTX 6.1 on `sm_70`. The important integration detail is the `EXTGEOM` check prefix, which turns on extended WMMA geometries while still excluding ints, sub-ints, MMA, doubles, alt-float, and ldmatrix.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx63-sm72.py`
PTX 6.3 / `sm_72` wrapper around `wmma.main()`. Compared with earlier variants it enables `INT` coverage but still excludes sub-integer WMMA, MMA, double, alt-float, and ldmatrix, so it anchors the feature boundary for integer WMMA introduction.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx63-sm75.py`
PTX 6.3 / `sm_75` wrapper enabling both `INT` and `SUBINT` check prefixes. Its role is to validate the architecture threshold where sub-integer WMMA forms become legal; dependency and risk remain concentrated in `wmma.py`.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx64-sm70.py`
Wrapper for PTX 6.4 on `sm_70+`; it enables `MMA` checks in addition to extended geometry. This file marks the transition from WMMA-only coverage to the lower-level `mma.sync` family.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx65-sm75.py`
PTX 6.5 / `sm_75+` WMMA driver; check prefixes enable `INT`, `SUBINT`, `MMA`, `PTX65MMA`, and `PTX65LDMATRIX`. It is the first wrapper expecting `ldmatrix.sync.aligned` coverage, so it ties generator feature predicates to both PTX version and SM floor.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx71-sm80.py`
PTX 7.1 / `sm_80+` wrapper enabling the broadest classic feature set: integer/sub-integer, MMA, alt-float, double, PTX65 MMA/LDMATRIX, and PTX71 MMA. It acts as the “Ampere-era” umbrella entrypoint for `wmma.py`’s richer type matrix.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx78-sm90.py`
Minimal wrapper for PTX 7.8 on `sm_90`; unlike older wrappers it only checks `PTX78STMATRIX-DAG`, reflecting that this variant is mainly about `stmatrix` support. Dependency is still `wmma.main()`, but the check surface is intentionally narrow.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx86-sm100a.py`
PTX 8.6 / `sm_100a` wrapper enabling `PTX86LDMATRIX-DAG` and `PTX86STMATRIX-DAG`. Its role is to exercise architecture-family-specific matrix load/store forms introduced beyond the classic SM80/90 path.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx86-sm101a.py`
Same structure as the `sm_100a` variant, but parameterized for `sm_101a`; it checks that the same PTX 8.6 matrix forms remain available on the adjacent architecture. Useful study note: the generator distinguishes “arch accel” and “family specific” features using suffixed SM encodings.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx87-sm120a.py`
PTX 8.7 / `sm_120a` wrapper with only llc/ptxas verification and no extra FileCheck prefixes. That suggests the detailed expectations are emitted by `wmma.py` without needing feature-subset gating at this entrypoint.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm100f.py`
PTX 8.8 / `sm_100f` wrapper around `wmma.main()`. It is one of the family-specific “f” architecture tests; study note is that `wmma.py` treats `f` and `a` suffixes differently via `parseGpuArch` and feature helpers.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm120a.py`
PTX 8.8 / `sm_120a` wrapper with standard llc and ptxas validation. Integration detail is that `gpu-arch=120a` feeds `parseGpuArch`, producing both an SM family value and an arch-accel flavor bit used by later sparse/block-scale predicates.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm120f.py`
PTX 8.8 / `sm_120f` wrapper. Its role is to cover the sibling family-specific feature path for `120f`; risk is that subtle `a` vs `f` gating bugs in `wmma.py` would only appear in these late-version wrappers.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx90-sm110f.py`
PTX 9.0 wrapper whose filename says `sm110f` but comments and RUN lines use `gpu-arch=110a` / `sm_110a`; that mismatch is the most important visible risk. Functionally it still just imports `wmma` and runs the shared generator.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx91-sm120a.py`
PTX 9.1 / `sm_120a` wrapper. It exists to drive the newest feature predicates in `wmma.py`, especially block-scale and family-specific sparse MMA paths gated on PTX 9.1 plus `120a`.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx91-sm120f.py`
PTX 9.1 / `sm_120f` counterpart to the previous file. Its main integration value is cross-checking that `parseGpuArch("120f")` and `has_family_specific_features()` admit the intended late-generation forms.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma.py`
Primary generator for NVPTX WMMA/MMA/LDMATRIX/STMATRIX tests. Core symbols are the type/fragment/model classes (`MMAType`, `MMAFrag`, `MMAOp`), huge `nregs` tables encoding ABI/register packing, feature predicates (`is_*_supported`), and templated emitters for load/store/mma/sparse/block-scale variants; `parseGpuArch` maps suffixes like `a`/`f` into `sm_version` and `full_sm_version`, which drive late-PTX family gating. It integrates directly with wrapper scripts and FileCheck by printing both IR and a generated intrinsic inventory; the main risks are brittle hand-maintained capability matrices, duplicate business rules across predicate functions, and easy-to-miss mismatches between PTX/SM comments, templates, and encoded feature thresholds.

## `sources/llvm-project/llvm/test/CodeGen/PowerPC/aix-overflow-toc-data.py`
Generates an LLVM IR stress test with 8195 `toc-data` globals and stores to each, targeting AIX XCOFF TOC-data addressing overflow boundaries. Key configuration is `attributes #0 = { "toc-data" }`; integration is via `llc` assembly checks and `llvm-objdump` relocation checks around the 32 KB signed-offset wrap point. Risk is mainly off-by-one sensitivity in entry counts and relocation index expectations.

## `sources/llvm-project/llvm/test/CodeGen/PowerPC/aix-overflow-toc.py`
Similar generator, but for normal TOC entries rather than `toc-data`, using 12290 globals to cross 32-bit and 64-bit TOC offset cutovers. Important visible configuration is `-data-sections=false`, and the checks distinguish `lwz` vs `ld` plus secondary `-65536` / `-131072` offset folding in assembly. Study note: the file intentionally omits the 64-bit objdump test because XCOFF64 dump support was incomplete.

## `sources/llvm-project/llvm/test/CodeGen/PowerPC/lit.local.cfg`
Local lit gating for PowerPC CodeGen tests; it marks the directory unsupported unless `"PowerPC"` is in `config.root.targets`, adds `.py` as a test suffix, and optionally injects a `git-revision` substitution/feature by running `git rev-parse`. Dependency is Python `subprocess` and repository state; risk is environmental nondeterminism when the source tree is not a git checkout, handled by returning `None`.

## `sources/llvm-project/llvm/test/CodeGen/PowerPC/xxpermdi_mnemonics.s`
LLVM IR + FileCheck test for mnemonic selection of Power8 vector permute/shuffle idioms. The important integration point is target/assembler mode: old AIX syntax expects `xxmrghd`/`xxmrgld`, while Linux or `+modern-aix-as` should emit `xxspltd`; `swap`, `mergehi`, and `mergelo` remain stable. Risk is mnemonic churn across assembler dialect support rather than semantic lowering.

## `sources/llvm-project/llvm/test/CodeGen/RISCV/lit.local.cfg`
Simple target gate: disables the directory unless `"RISCV"` is present in `config.root.targets`. No other behavior or dependencies are visible.

## `sources/llvm-project/llvm/test/CodeGen/SPARC/lit.local.cfg`
Simple lit target gate for `"Sparc"`. Integration role is purely to suppress irrelevant tests on non-SPARC builds.

## `sources/llvm-project/llvm/test/CodeGen/SPIRV/lit.local.cfg`
Target gate for `"SPIRV"` plus optional tool feature plumbing when `config.spirv_tools_tests` is enabled. Important dependency is `lit.llvm.llvm_config.add_tool_substitutions` for `spirv-dis`, `spirv-val`, `spirv-as`, and `spirv-link`; risk is external-tool availability divergence from target registration.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-01.py`
Generates a large CFG to test conditional branch relaxation when code size alone pushes branches out of range. Key knobs are `branch_blocks = 10` and `main_size = 0xFFD8`; the IR structure deliberately creates forward and backward branches around a long main block so FileCheck can distinguish short vs long forms and document the conservative algorithm’s extra-long branches.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-02.py`
Builds many aligned small blocks to force branch-range issues due to alignment padding rather than instruction count inside a single block. Important configuration is `-align-all-blocks=8` and `blocks = 256 + 4`; study note is that the “range math” lives in comments and is part of the test oracle.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-03.py`
Large-range test for 32-bit compare-and-branch fusion (`crje` vs compare + branch). It generates sign-extended byte compares around a big middle block, verifying where the backend can keep compact compare-branch forms and where it must relax.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-04.py`
64-bit analogue of the previous file, using `i64` compares and checking `cgrje` opportunities. The comments explicitly note one unnecessarily long forward branch, so part of the test documents current conservative behavior rather than ideal output.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-05.py`
Exercises 32-bit compare-immediate-and-branch range handling using `icmp slt` against constants. It is structurally the same range harness as the compare-and-branch tests, but the expected mnemonics are `cijl`/`chi + jgl`; useful for studying how immediate compare fusion degrades under distance pressure.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-06.py`
64-bit version of compare-immediate range testing, checking `cgijl` versus `cghi + jgl`. Again the visible risk is off-by-one range boundary behavior, and the comments codify one conservative missed compact form.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-07.py`
Generates nested counted loops to test when `BRCT` remains in range and when the backend must fall back to `AHI` plus long branch. Key parameters are `branch_blocks = 8` and `main_size = 0xFFD8`; the phis and loop nesting are intentionally shaped so loop 6 is just in range and loop 7 is not.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-08.py`
64-bit counted-loop counterpart using `BRCTG` and `AGHI`. It plays the same frame-size/range game as branch-range-07, but because 64-bit loads are larger the cutoff moves earlier, which is the core study point.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-09.py`
Tests 32-bit compare-logical-and-branch range handling using `icmp ult`. Output checks split between `clrjl` and `clr + jgl`, showing how unsigned compare-branch fusion is relaxed under large distances.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-10.py`
64-bit unsigned compare-and-branch range test using `clgrjl` and `clgr + jgl`. The generated control-flow skeleton mirrors earlier range tests, making it useful for comparing signed vs unsigned fusion behavior.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-11.py`
Tests 32-bit compare-logical-immediate-and-branch with pre-subtracted values (`sub` then `icmp ult`). The interesting visible detail is that the test deliberately forces the backend into `clfi`/`clijl` forms after arithmetic, not plain loads, so instruction sizing includes the subtract.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-12.py`
64-bit version of the previous file using `clgfi`/`clgijl`. It validates long-branch relaxation for compare-logical-immediate after `sg`, with comments again documenting a conservative missed compact case.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-13.py`
Stress test for inline assembly sizing in long-branch relaxation. It emits 11,000 identical `tail call asm` operations in a self-loop block so the branch across the block must be relaxed correctly; risk is that any change in asm size modeling breaks the `jg` expectation.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/debug-instrref-brct.py`
Prints MIR directly to test the `systemz-long-branch` pass while preserving instruction-reference debug substitutions. Key symbols are MIR `debug-instr-number` tags and the expected `debugValueSubstitutions` mapping from original `BRCT` operands to relaxed `AHI`/`BRCL`; this is integration coverage for debug-info repair during branch expansion.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/large-ada-01.py`
Generates 35,000 external calls to bloat the z/OS ADA and then takes a function descriptor address, checking that the backend uses a large-offset retrieval sequence (`llilf` + `la`). Purpose is ABI-specific addressability under oversized descriptor areas.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/large-ada-02.py`
Variant of the large-ADA test that forces register `r8` through inline asm so the address materialization uses `algfi` followed by `la 8,0(8)`. It depends on register allocation behavior plus the same huge call fanout as the previous test; risk is that register forcing via inline asm is fragile.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/lit.local.cfg`
Marks the `Large` subtree as long-running: only `.ll` and `.py` are accepted, it requires the `long_tests` feature, and it also gates on the `"SystemZ"` target. Integration role is test-suite cost control.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/spill-01.py`
Constructs enough live `i64` values to force out-of-range spill slots and verify that spills/reloads use `lay` plus `mvc` when MVC offsets exceed the direct frame range. The comments encode exact frame accounting assumptions, making them part of the test logic.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/spill-02.py`
More complex spill stress test where both source and destination frame indices are out of MVC range and emergency spill slots are needed. It combines a large `alloca`, many live registers, a conditional block split, and a spilled incoming argument to validate the backend’s emergency-address materialization and restore sequencing.

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/lit.local.cfg`
Simple `"SystemZ"` target gate for the non-`Large` SystemZ CodeGen tests.

## `sources/llvm-project/llvm/test/CodeGen/Thumb/lit.local.cfg`
Simple `"ARM"` target gate for Thumb CodeGen tests.

## `sources/llvm-project/llvm/test/CodeGen/Thumb2/lit.local.cfg`
Simple `"ARM"` target gate for Thumb2 CodeGen tests.

## `sources/llvm-project/llvm/test/CodeGen/VE/VELIntrinsics/lit.local.cfg`
Simple `"VE"` target gate for VE intrinsic tests.

## `sources/llvm-project/llvm/test/CodeGen/VE/lit.local.cfg`
Simple `"VE"` target gate for general VE CodeGen tests.

## `sources/llvm-project/llvm/test/CodeGen/WebAssembly/lit.local.cfg`
Simple `"WebAssembly"` target gate for Wasm CodeGen tests.

## `sources/llvm-project/llvm/test/CodeGen/WebAssembly/multivalue-stackify.py`
Exhaustive generator for small SSA programs intended to stress Wasm multivalue register stackification. Core logic enumerates use/def patterns (`possible_ops`, `generate_programs`), filters them with heuristics (`has_unused_op`, `has_multivalue_use`, `has_mvp_use`, `is_interesting`), and prints synthetic IR functions plus declarations; integration is with `update_llc_test_checks.py`. Risk is that the heuristics intentionally under-sample the search space, so coverage is curated rather than complete.

## `sources/llvm-project/llvm/test/CodeGen/WinCFGuard/lit.local.cfg`
Simple `"X86"` target gate for WinCFGuard tests.

## `sources/llvm-project/llvm/test/CodeGen/WinEH/lit.local.cfg`
Simple `"X86"` target gate for WinEH tests.

## `sources/llvm-project/llvm/test/CodeGen/X86/GC/lit.local.cfg`
Simple `"X86"` target gate for X86 GC CodeGen tests.

## `sources/llvm-project/llvm/test/CodeGen/X86/lit.local.cfg`
Simple `"X86"` target gate for X86 CodeGen tests.

## `sources/llvm-project/llvm/test/CodeGen/XCore/lit.local.cfg`
Simple `"XCore"` target gate.

## `sources/llvm-project/llvm/test/CodeGen/Xtensa/lit.local.cfg`
Simple `"Xtensa"` target gate.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/cfa-corner-cases.s`
Assembly negative test for DWARF CFI validation around CFA/register updates. It intentionally mismatches stack-pointer changes and `.cfi_adjust_cfa_offset`, expecting precise diagnostics; integration is `llvm-mc --validate-cfi` plus plain assembly mode to ensure the source still assembles.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/empty-nested-frames.s`
Tests that nested `.cfi_startproc` / `.cfi_endproc` pairs in pushed sections can validate without diagnostics even when frames are essentially empty. The visible TODO notes current reliance on `--allow-empty`, so empty-output handling is still incomplete.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/empty-section.s`
Minimal empty-frame validation case: a function with start/end proc markers and no body. Its role is to ensure the validator tolerates degenerate sections; like the previous file, the TODO indicates imperfect `--validate-cfi` UX.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/lit.local.cfg`
Simple `"X86"` target gate for DWARF CFI checker tests.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/multiple-sections.s`
Negative test covering repeated `.cfi_startproc` blocks in one text section. It deliberately omits CFA updates after pushes in both frames so the validator must report both errors independently.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/nested-frames.s`
Negative test for nested frames across pushed sections, focusing on register changes (`%rbp`, `%rsi`) whose unwinding rules are live but not updated by matching directives. It exercises state separation between outer and inner procedures.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/single-func-cfa-mistake.s`
Single-function test that intentionally uses “wrong but present” CFA updates, expecting warnings rather than hard failures because detailed amount/register-change validation is not implemented yet. Study note: this file documents current validator limitations as much as intended behavior.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/single-func-missed-cfi-directive.s`
Negative case where `%rbp` is changed but no matching unwinding-rule update is provided before/after use. It isolates the validator’s “changed register used by unwinding rule but no directive” diagnostic.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/single-func.s`
Baseline positive/warning test for a normal frame-prologue/epilogue sequence. Like `single-func-cfa-mistake.s`, it currently expects warnings for changes the validator cannot fully reason about, so it doubles as a specification of incomplete implementation.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/spill-two-reg-reversed.s`
Negative test for incorrect unwind-rule restoration order while popping spilled registers. It marks `%rdi`/`%rsi` as same-value, spills both, then restores the wrong rule after pops so the validator should catch the mismatched `%rdi` update.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/spill-two-reg.s`
Positive counterpart showing coordinated `.cfi_adjust_cfa_offset` and `.cfi_same_value` / `.cfi_rel_offset` updates for two spilled registers. The validator still emits warnings due to incomplete change analysis, but no errors are expected.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/unsupported-directives.s`
Checks validator handling of unsupported CFI directives such as `.cfi_remember_state`, `.cfi_escape`, `.cfi_restore`, and `.cfi_restore_state`. The core behavior is graceful warnings and continued processing rather than rejection.

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/update-with-no-cfi.s`
Negative test for mutating registers whose unwind rules are active but unchanged by any CFI directive. It uses `same_value` for four GPRs, writes each, and expects per-register errors; good study case for the validator’s basic dataflow model.

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/asm-cu-language.s`
Checks DWARF compile-unit language encoding for pure assembly on AArch64 across DWARF versions 2, 4, and 6. The visible compatibility point is that older versions use `DW_AT_language = DW_LANG_Mips_Assembler`, while DWARF 6 uses `DW_AT_language_name = DW_LNAME_Assembly`.

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/debugframeinfo.s`
Ensures `.cfi_sections .debug_frame` emits unwind info into `.debug_frame` rather than `.eh_frame`, even with personality/LSDA directives present. Integration is `llvm-dwarfdump -debug-frame`; the test is more about section routing than contents.

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/eh_frame.s`
Object-level `.eh_frame` byte-layout test for AArch64. Important study notes are the hardcoded assumptions called out in comments: return-address register `x30`, augmentation string `"zR"`, and pointer format `0x1b`; the rest of the checked bytes are treated as stable implementation details.

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/frame-loclistx.s`
Large handcrafted DWARF v5 assembly test for `DW_FORM_loclistx` and symbolizer frame variable reporting. It builds full `.debug_*` sections, a loclist table, and line info for a single local `x`; integration is `llvm-symbolizer`, and the key visible dependency is consistency between `.debug_loclists`, `.debug_info`, and line-table offsets.

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/lit.local.cfg`
Simple `"AArch64"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/stack-tagging-cfi.s`
Checks that `.cfi_mte_tagged_frame` causes the EH-frame augmentation string to include `G` (`"zRG"`). This is a focused integration test for AArch64 MTE unwind metadata.

## `sources/llvm-project/llvm/test/DebugInfo/AMDGPU/dwarfdump-rel.yaml`
YAML2OBJ test for `llvm-dwarfdump` handling of REL relocations in AMDGPU ELF debug sections. Important configuration is the split between `.debug_info`, `.debug_str_offsets`, and corresponding `.rel.*` sections using `R_AMDGPU_ABS32`; risk is relocation resolution bugs in non-RELA flows.

## `sources/llvm-project/llvm/test/DebugInfo/AMDGPU/heterogeneous-dwarf-cfi-directives.s`
Assembler test for AMDGPU-specific heterogeneous CFI directives that describe register pairs, vector lanes, offsets, and masks. Key directives are `.cfi_llvm_register_pair`, `.cfi_llvm_vector_registers`, `.cfi_llvm_vector_offset`, and `.cfi_llvm_vector_register_mask`; the FileCheck focus is on emitted `DW_CFA_expression` forms and absence of unrelated expressions.

## `sources/llvm-project/llvm/test/DebugInfo/AMDGPU/lit.local.cfg`
Simple `"AMDGPU"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/AMDGPU/print-reg-name.s`
Tests assembly printing of CFI directives for AMDGPU DWARF registers. The visible limitation is documented inline: register names in emitted directives are not yet pretty-printed, so checks expect numeric register ids like `2560` even when source used `v0`.

## `sources/llvm-project/llvm/test/DebugInfo/ARM/dwarfdump-rela.yaml`
YAML2OBJ test for ARM RELA relocation handling in debug info, including an intentionally artificial `R_ARM_REL32` reference from a CU to a base-type DIE. It validates that `llvm-dwarfdump` resolves both string and type references correctly; risk is relocation-form arithmetic mistakes.

## `sources/llvm-project/llvm/test/DebugInfo/ARM/lit.local.cfg`
Simple `"ARM"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/BPF/lit.local.cfg`
Simple `"BPF"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/COFF/AArch64/lit.local.cfg`
Simple `"AArch64"` target gate for COFF debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/COFF/ARMNT/lit.local.cfg`
Simple `"ARM"` target gate for ARMNT COFF debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/COFF/lit.local.cfg`
Simple `"X86"` target gate for generic COFF debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/COFF/trailing-inlined-function.s`
Large handcrafted Windows COFF/CodeView assembly validating inline site records and line tables when inlined failure blocks are sunk after the main return path. Important symbols are `.cv_inline_site_id`, `.cv_inline_linetable`, and the hand-authored `.debug$S` / `.debug$T` subsections; integration is `llvm-readobj --codeview`. Main risk is brittleness: offsets, lengths, and subsection ordering are tightly coupled to the encoded object layout.

## `sources/llvm-project/llvm/test/DebugInfo/CSKY/eh-frame.s`
Minimal CSKY `.eh_frame` content test. It checks CIE defaults such as return-address column 15 and CFA register R14, plus an FDE covering the tiny function; useful as a baseline for a relatively new backend’s unwind emission.

## `sources/llvm-project/llvm/test/DebugInfo/CSKY/lit.local.cfg`
Simple `"CSKY"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/Generic/lit.local.cfg`
Generic debug-info gate: disables tests when there is no target triple, and also excludes `nvptx` and `xcore`. The role is to keep “generic” tests on targets with sufficiently standard debug-info behavior.

## `sources/llvm-project/llvm/test/DebugInfo/Hexagon/lit.local.cfg`
Simple `"Hexagon"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/accel-imported-declaration.cpp`
Small C++ source used to produce debug-info fixtures around namespace aliases, `using namespace`, and imported declarations. Important symbols are `A::B::C::a`, alias `A::C`, and `using B::C::a`; its integration role is as a build recipe input, not a runtime test.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/arange-overlap.cc`
Fixture source for overlapping arange/linkage scenarios across two compile units controlled by `FILE1`. Key configuration is the macro-selected `FUNC_NAME`/`FUNC_BODY`; the build comments show it is meant for shared-library linking tests involving partial overlap of method bodies.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/check-fake-use.py`
Utility script that parses `llvm-dwarfdump` output to verify a formal parameter’s location list covers the full function body from `prologue_end` to `epilogue_begin`. Core logic uses regexes for `.debug_info`, `.debug_line`, and `.debug_loc`; risk is parser fragility against output-format changes, and the final error string contains a minor formatting typo in the message text.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/cross-cu-inlining.c`
Two-mode source (`A_C`/`B_C`) used to create cross-CU inlining fixtures. Purpose is simple: one CU defines `main` and an extern, the other provides an `always_inline` definition of `func`; build comments describe the intended link/inline pipeline.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-inl-test.cc`
Small inline-heavy C++ fixture including `dwarfdump-inl-test.h`. It defines `inlined_f()` calling `inlined_g()` and `main()` calling `inlined_f()`, serving as source for inlining/high-PC debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-inl-test.h`
Header fixture defining nested inline functions `inlined_h()` and `inlined_g()`. Its only role is to provide a multi-level inline call chain for external debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-macro-cmd.h`
One-line header defining `M4`; it exists specifically to test macro debug info for command-line forced includes.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-macro.cc`
Macro-debug-info source with local defines, an include, and build instructions using `-g3`, `-DM3=Value3`, and forced inclusion of `dwarfdump-macro-cmd.h`. The visible role is to create rich macro provenance across source, included header, command line, and redefinition.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-macro.h`
Header fixture for macro-debug tests: it undefines and redefines `M1`. This is specifically useful for testing macro history/redefinition records.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-pubnames.cc`
C++ fixture containing member functions, static members, globals, and namespace-scoped entities. It is designed to populate pubnames/pubtypes-like indexes with a representative set of symbol kinds.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test-32bit.elf.c`
Simple 32-bit C fixture with global-variable references and nested calls (`foo`, `bar`). It is intended as a generic ELF debug-info input, likely for location/range and symbolizer coverage.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test-loc-list-32bit.elf.cpp`
32-bit C++ fixture using a namespace, struct copy constructor declaration, and a branch that returns one of two aggregate parameters. Purpose is to produce parameter/location-list debug info in a small form.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test-zlib.cc`
Simple C++ program with build notes for producing compressed debug sections via linker or assembler (`zlib` and `zlib-gnu`). The source itself is trivial; the important configuration is in the comments.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test.cc`
General-purpose C++ debug-info fixture with a small class, one helper, and `main()`. Comments show it is also reused as input for DWZ tests and Mach-O variants, so its integration role is broad.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test2-helper.cc`
Tiny helper TU defining `extern "C" int a()`. It exists solely to pair with `dwarfdump-test2-main.cc` in multi-CU/link tests.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test2-main.cc`
Companion TU calling `extern "C" int a()` from `main()`. Build comments indicate it is used to make a linked executable with GCC for debug-info inspection.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test3-decl2.h`
Empty header placeholder. Its likely role is include-path or imported-declaration scaffolding; no visible symbols or logic are present.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test4-decl.h`
One-line inline function declaration/definition `a()`. It is shared by two TUs to create debug info around inline functions defined in headers.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test4-part1.cc`
First TU including the inline header and defining `c(){a();}`. The build comments show it is meant to be linked with part2 into a shared object, exercising duplicated inline debug info across TUs.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test4-part2.cc`
Second TU mirroring part1 but defining `d(){a();}`. Its role is to complete the multi-TU inline-header fixture.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-type-units.cc`
Small fixture with two empty structs used to generate DWARF type units (`-fdebug-types-section`). Purpose is to create distinct referenced types so consumers can test type-unit parsing/resolution.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/llvm-symbolizer-dwo-test.cc`
Simple split-DWARF source with functions `f`, `g`, and `main`. Build comments specify `-gsplit-dwarf`; integration role is symbolizer support for `.dwo` companion data.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/llvm-symbolizer-test.c`
Empty C source placeholder. No visible symbols or logic; its presence suggests some tests only need a path or an empty translation unit.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/macho-universal.cc`
Very small C++ source used to create a Mach-O universal binary (`-arch x86_64 -arch i386`). It provides one helper `inc` and `main`, just enough for symbolization/debug tests across slices.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/symbolize-64bit-addr.c`
Minimal `_start` definition used to build an executable linked at a very high 64-bit address (`0xffffffff00000000`). The key configuration is in the build comments; source complexity is intentionally zero.

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/typeunit-header.s`
Handwritten `.debug_types` object fixture to test validation of DWARF v4 type-unit headers, specifically that `type_offset` is checked against the unit length. Important content is the deliberately simple abbrev/type DIE layout; risk is byte-level brittleness, but that is inherent to the purpose.

## `sources/llvm-project/llvm/test/DebugInfo/KeyInstructions/X86/lit.local.cfg`
Simple `"X86"` target gate for key-instruction debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/Lanai/lit.local.cfg`
Simple `"Lanai"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/LoongArch/lit.local.cfg`
Simple `"LoongArch"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/M68k/lit.local.cfg`
Simple `"M68k"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/MIR/AArch64/lit.local.cfg`
Simple `"AArch64"` target gate for MIR debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/MIR/ARM/lit.local.cfg`
Simple `"ARM"` target gate for MIR debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/MIR/Hexagon/lit.local.cfg`
Simple `"Hexagon"` target gate for MIR debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/MIR/InstrRef/lit.local.cfg`
Simple `"X86"` target gate for MIR instruction-reference debug tests.

## `sources/llvm-project/llvm/test/DebugInfo/MIR/Mips/lit.local.cfg`
Simple `"Mips"` target gate for MIR debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/MIR/SystemZ/lit.local.cfg`
Simple `"SystemZ"` target gate for MIR debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/MIR/X86/lit.local.cfg`
Simple `"X86"` target gate for MIR debug-info tests.

## `sources/llvm-project/llvm/test/DebugInfo/MIR/lit.local.cfg`
Sets MIR test suffixes to `[".mir"]`. This is shared config infrastructure for the MIR subtree rather than a target gate.

## `sources/llvm-project/llvm/test/DebugInfo/MSP430/lit.local.cfg`
Simple `"MSP430"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/Mips/lit.local.cfg`
Simple `"Mips"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/NVPTX/lit.local.cfg`
Simple `"NVPTX"` target gate.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/DIA/lit.local.cfg`
Feature gate for DIA-backed PDB tests: `config.unsupported = not config.have_dia_sdk`. Dependency is external DIA SDK presence rather than target support.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/debug-subsections.yaml`
Synthetic PDB/YAML fixture describing DBI modules and many subsection kinds: cross-module exports/imports, file checksums, line tables, inlinee lines, string tables, symbols, and frame data. Its integration role is to feed PDB readers/writers with representative subsection payloads, including unusual subsection kinds that “don’t normally appear”; risk is schema drift against yaml2pdb expectations.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/empty.cpp`
Minimal Windows C++ program (`main` returns 42) with `__purecall` stub. It exists as a tiny source for PDB generation and matching the paths referenced in `debug-subsections.yaml`.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-array.cpp`
Windows C++ fixture meant to exercise PDB type emission for arrays of builtins, function pointers, member-data pointers, and member-function pointers. Key symbols are `IA`, `CIA`, `VIA`, `FA`, `MDA`, and `MFA`; study note: the source is intentionally type-centric and largely ignores runtime behavior.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-class.cpp`
Broad class/type-system fixture covering empty structs, constructors, assignment, conversion operators, nested classes, operator overloading, unions, enum classes, scoped/local/anonymous types, and cv/unaligned qualifiers via templates. Integration role is to populate PDB class/type records with a wide spread of constructs in one compile.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-enum.cpp`
Enumeration-focused fixture spanning signed/unsigned integer widths, character-based enums, `bool`, enum class, nested enums, and cv-qualified template uses. It is designed to exercise PDB enum record encoding and pretty-printing across many underlying types and value ranges.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-function.cpp`
Function-signature fixture for PDB covering calling conventions (`__cdecl`, `__stdcall`, `__fastcall`, `__vectorcall`, `__thiscall`), member qualifiers, parameter passing forms, modified/pointer parameters, RVO, and virtual inheritance. The visible dependency is x86 codegen for correct calling-convention records.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-pointer.cpp`
Pointer/reference/member-pointer fixture using a small `Foo` class and template `f`. It covers raw pointers, `__unaligned`, `__restrict`, cv-qualified pointers, lvalue/rvalue references, data-member pointers, and member-function pointers, all aimed at diverse PDB pointer type records.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-type.cpp`
Large “kitchen sink” type fixture for PDB: struct/class/enum/nested enum/bitfields/static members/overloads/inheritance/virtual inheritance/union/array/modifiers and references. The point is to trigger many CodeView LF_* records from ordinary C++ source; runtime logic is irrelevant.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-type.yaml`
Hand-authored CodeView type stream fixture enumerating many LF_* records directly, including procedures, member functions, field lists, enums, class/interface/structure records, inheritance, and modifiers. It complements `every-type.cpp` by testing parser/printer behavior at the serialized-record level; risk is byte/schema brittleness.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/global-name-lookup.cpp`
PDB fixture for global-name hash lookup, especially overloaded global functions and a static function. The important study note is in the comment: `OvlGlobalFn` must hash into the last bucket to exercise final-bucket lookup logic, so seemingly harmless renames can break the test’s intent.
