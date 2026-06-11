## `sources/llvm-project/llvm/test/MC/AMDGPU/sop2.s`
- Purpose: MC encoding/diagnostic coverage for AMDGPU `SOP2` scalar ALU instructions across `SI/CI`, `VI/GFX8-9`, `GFX9`, and `GFX10`.
- Important symbols/config: `RUN` lines vary `-mcpu` and use positive encoding checks plus negative `-filetype=null` diagnostics. Prefixes like `SICI`, `GFX89`, `GFX9`, `GFX10`, `NOSICIVI`, `NOGFX9` partition expected behavior by ISA generation.
- Dependencies: `llvm-mc` assembler/disassembler printing and `FileCheck`; instruction support depends on GPU-specific register files (`null`, high SGPRs like `s101`, trap/temp regs indirectly via target rules).
- Integration role: Guards opcode number drift, literal encoding rules, register availability, and feature gating for newer scalar ops such as `s_lshl*_add_u32`, `s_mul_hi_*`, `s_endpgm`-adjacent branch/fork forms.
- Risks: Dense opcode table means easy off-by-one regressions between generations; tests also encode ABI-sensitive register availability changes (`s102` only on newer GPUs, `null` acceptance only where supported).
- Study notes: Watch the systematic opcode renumbering between `SICI` and `GFX89`, and the mix of “same mnemonic, different opcode” vs “instruction not supported on this GPU”.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopc-err.s`
- Purpose: Negative parser/validator tests for `SOPC` compare-related syntax, especially `s_set_gpr_idx_on` and literal-operand uniqueness.
- Important symbols/config: `gpr_idx(...)` mini-syntax is tested for malformed modes, duplicates, missing punctuation, and non-absolute expressions; compare instructions reject two distinct literal operands.
- Dependencies: `llvm-mc` expression parser, operand validator, and `FileCheck` error matching; target fixed to `tonga` (`VI`) because `s_set_gpr_idx_on` is VI-only.
- Integration role: Ensures assembler diagnostics stay precise for custom AMDGPU operand grammars, not just generic parse failures.
- Risks: Parser refactors could accidentally accept invalid mode lists or degrade message quality; unique-literal constraint is easy to break when normalizing immediates.
- Study notes: This file is mostly about front-end operand parsing, not encoding.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopc.s`
- Purpose: Positive/negative coverage for `SOPC` scalar compare/control instructions, including 32-bit compares, VI-only 64-bit compares, and `gpr_idx` forms.
- Important symbols/config: `gpr_idx` aliases and expressions normalize to canonical printed forms like `gpr_idx(SRC0,SRC1,...)`; `s_setvskip` and `s_set_gpr_idx_on` are explicitly feature-gated.
- Dependencies: `llvm-mc`, `FileCheck`, GPU feature tables for `tahiti`, `fiji`, `gfx1010`.
- Integration role: Verifies encoding, pretty-print canonicalization, and generation-dependent enablement of `SOPC` instructions and VGPR-index control syntax.
- Risks: Canonical print order for `gpr_idx(...)` is semantically important; regressions may pass encoding but fail normalization or support gating.
- Study notes: Compare the same operand expressed numerically and structurally; the file exercises expression folding as much as raw opcodes.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopk-err.s`
- Purpose: Negative tests for `SOPK` immediates, `hwreg`/structured register operands, hardware-register support by GPU generation, and signed/unsigned immediate bounds.
- Important symbols/config: Covers `s_setreg_b32`, `s_setreg_imm32_b32`, `s_getreg_b32`, `s_cbranch_i_fork`, and small-immediate compare/multiply instructions like `s_cmpk_le_u32`, `s_mulk_i32`.
- Dependencies: Assembler structured operand parser for `hwreg(...)` and `{id:, offset:, size:}` forms; target matrix spans `SICI`, `VI`, `GFX9`, `GFX10`, `GFX11`.
- Integration role: Protects both grammar correctness and per-generation hardware-register namespace validation.
- Risks: Hardware register IDs are reused/reinterpreted across generations; structured syntax validation has many edge cases and duplicate-field traps.
- Study notes: Good reference for exact diagnostic strings emitted by `hwreg` parsing and for where hardware-register names become legal.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopk.s`
- Purpose: Broad positive coverage for `SOPK` encodings, `getreg/setreg` hardware-register operands, `hwreg` aliases, expressions, and newer scalar control-flow instructions.
- Important symbols/config: Prefixes `SICI`, `VI9`, `GFX9`, `GFX10`, `GFX11` capture opcode movement across generations; tests include canonicalization from raw integers to symbolic `hwreg(...)` names.
- Dependencies: `llvm-mc`, `FileCheck`, target-specific hardware-register tables, expression folding, and operand printers.
- Integration role: Serves as the main executable spec for scalar immediate encoding and hardware-register operand semantics, including evolving meanings of register IDs `15..25`.
- Risks: Same raw `hwreg(N)` can print differently by GPU family; tests rely on canonical pretty-printing as much as bytes, so formatter changes are breaking.
- Study notes: Pay attention to `HW_REG_*` remapping on `GFX9/GFX10/GFX11`, plus `s_call_b64` and `s_endpgm_ordered_ps_done` which expose newer control-flow features.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopp-err.s`
- Purpose: Negative coverage for `SOPP` message syntax (`sendmsg`), `s_waitcnt`, `s_waitcnt_depctr`, and branch-offset validation.
- Important symbols/config: Tests message ID/operation/stream rules, GPU-specific message availability, counter name/value parsing, duplicate depctr fields, and 16-bit signed branch offset limits.
- Dependencies: AMDGPU-specific operand parsers for `sendmsg(...)`, wait-counter grammars, and depctr field encodings; multiple target families through `gfx1200`.
- Integration role: Keeps high-surface-area parser diagnostics stable for control/ordering instructions that are ABI- and scheduler-relevant.
- Risks: `sendmsg` semantics change across generations; depctr counters are especially brittle because syntax is permissive but value ranges are tiny and target-dependent.
- Study notes: This file is a map of assembler-front-end policy, especially for when a token sequence is syntactically valid but semantically unsupported.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopp-gfx10.s`
- Purpose: GFX10-specific positive tests for `s_sendmsg` numeric/symbolic forms and `s_waitcnt_depctr` encoding/canonicalization.
- Important symbols/config: `sendmsg` IDs `9..11` print as `MSG_GS_ALLOC_REQ`, `MSG_GET_DOORBELL`, `MSG_GET_DDID`; depctr fields normalize combined forms and support both separators and `&`.
- Dependencies: `llvm-mc -mcpu=gfx1010`, `FileCheck`, autogenerated check comments.
- Integration role: Documents GFX10-only control-message namespace and the exact packing behavior of depctr bitfields.
- Risks: Depctr canonical printer drops redundant fields by saturating to all-ones semantics; easy source of silent pretty-print drift.
- Study notes: Compare explicit field lists with raw immediates like `-32768` and `0xffff` to understand depctr decoding.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopp-gfx9.s`
- Purpose: GFX9-specific positive tests for `s_sendmsg` aliases and `s_waitcnt` encoding, especially expanded `vmcnt` range.
- Important symbols/config: Numeric message IDs `5..10` map to GFX9-only/system messages; `s_waitcnt` accepts multiple syntaxes and shows widened `vmcnt` values up to `62`.
- Dependencies: `llvm-mc -mcpu=gfx900`, `FileCheck`, autogenerated checks.
- Integration role: Captures generation-specific counter layout changes and message namespace additions beyond older SI/VI behavior.
- Risks: Wait-counter field packing differs materially from older GPUs; a backend bug can preserve assembly syntax but emit wrong bit layout.
- Study notes: This file is useful for studying GFX9’s larger `vmcnt` encoding and canonical printing with omitted counters.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopp.s`
- Purpose: Baseline `SOPP` positive coverage for scalar flow-control, wait counters, message sending, VI-only GPR-index controls, and simple expression-based branch offsets.
- Important symbols/config: Tests `s_nop`, `s_endpgm`, branch-family encodings, `s_waitcnt` saturation aliases (`*_sat`), `sendmsg(...)` symbolic and raw numeric forms, `s_sendmsghalt`, and VI-only `s_set_gpr_idx_*`/`s_endpgm_saved`/`s_wakeup`.
- Dependencies: `llvm-mc`, `FileCheck`, target split between default/SI and `fiji` for VI-only ops.
- Integration role: Core control-instruction conformance suite for the MC layer, mixing encoding validation with alias canonicalization and target gating.
- Risks: Numeric `sendmsg` forms intentionally bypass some symbolic validation, so alias printer changes can affect many lines; `s_waitcnt` saturation behavior is also easy to regress.
- Study notes: The file distinguishes “accepted raw encoding” from “symbolically understood message” behavior, which matters for backwards compatibility.

## `sources/llvm-project/llvm/test/MC/AMDGPU/spurious-pal-metadata.s`
- Purpose: Regression test that plain `amdhsa` assembly/object emission does not create unintended PAL metadata/note sections.
- Important symbols/config: Uses assembly and object dumping; checks `ASM-NOT: pal_metadata` and `OBJDUMP-NOT: section .note`.
- Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`; target is `amdgcn--amdhsa` with `fiji`.
- Integration role: Guards object-format cleanliness, preventing backend metadata leakage into the wrong ABI flavor.
- Risks: Small backend emission changes can silently add note sections; this is ABI/output-shape sensitive, not instruction sensitive.
- Study notes: Minimal file but important for object producer behavior, not assembler syntax.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sym_kernel_scope.s`
- Purpose: Tests special assembler symbols `.kernel.sgpr_count` and `.kernel.vgpr_count` and their scope/reset behavior across kernels.
- Important symbols/config: `.amdgpu_hsa_kernel` starts fresh counters; expressions can use these symbols to allocate later registers (`A`, `B`, `C`, `D`, `E`).
- Dependencies: `llvm-mc` symbol/evaluation machinery and register usage tracking.
- Integration role: Validates that kernel-local resource accounting is exposed as assembly expressions and resets correctly between kernels/text sections.
- Risks: Off-by-one counting or failing to reset counts can corrupt emitted metadata and downstream occupancy/resource calculations.
- Study notes: The later `K3` block is the key semantic test: counts are observable mid-assembly and feed back into operand selection.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sym_kernel_scope_agpr.s`
- Purpose: Extends kernel-scope symbol testing to `.kernel.agpr_count` on matrix/accumulator-capable GPUs.
- Important symbols/config: Runs on `gfx90a` and `gfx908`; uses `v_accvgpr_*` and `v_mfma_*` to grow AGPR/VGPR counts and show target-specific VGPR accounting.
- Dependencies: AGPR-aware register allocator/accounting in assembler; target features for matrix instructions.
- Integration role: Protects resource-count metadata for architectures where AGPRs interact with VGPR totals differently.
- Risks: AGPR/VGPR accounting differs between `gfx90a` and `gfx908`; mistakes here affect code object metadata and runtime launch configuration.
- Study notes: Compare identical AGPR use producing different VGPR totals on the two targets.

## `sources/llvm-project/llvm/test/MC/AMDGPU/sym_option.s`
- Purpose: Tests symbolic `.option.machine_version_{major,minor,stepping}` values per selected GPU.
- Important symbols/config: Separate `RUN` lines across many pre-GFX9 targets; output is just `.byte` expansion for the option symbols.
- Dependencies: Target identification tables inside assembler.
- Integration role: Ensures machine-version symbols remain stable for source that emits target-coded metadata or conditionally assembles.
- Risks: Renaming/reclassifying targets can silently break code that depends on these numeric version fields.
- Study notes: This is target-info plumbing, not instruction encoding.

## `sources/llvm-project/llvm/test/MC/AMDGPU/totalnumvgpr_mcexpr.s`
- Purpose: Tests `totalnumvgprs(agpr, vgpr)` MC expression evaluation on `gfx90a` and `gfx1010`.
- Important symbols/config: Shows plain VGPR counting on `GFX10` and AGPR-aware rounding/minimum behavior on `GFX90A`.
- Dependencies: MC expression evaluator with target-specific register accounting rules.
- Integration role: Validates symbolic resource computations used when assembling metadata or derived constants.
- Risks: AGPR rounding semantics are architecture-specific; errors can misstate occupancy-critical totals without affecting instruction encodings.
- Study notes: `totalnumvgprs(4,2) -> 8` on `gfx90a` is the important nontrivial rule.

## `sources/llvm-project/llvm/test/MC/AMDGPU/trap.s`
- Purpose: Verifies trap-handler register names (`ttmp*`, `tma_*`, `tba`, etc.), their encodings, and generation-specific availability.
- Important symbols/config: Covers scalar/vector ops using trap temporaries, wider trap-register tuples, SMRD loads into trap register blocks, and GFX9-only `ttmp12..15`.
- Dependencies: Register-name tables, aliasing rules for trap-related special registers, and generation-dependent register-file layouts.
- Integration role: Critical ABI/tooling test for trap handler assembly, where named special registers must map to exact physical encodings.
- Risks: Trap register numbering changed on `GFX9`; availability of `tma/tba` and large `ttmp` ranges is heavily target-dependent and easy to misencode.
- Study notes: This file is a strong reference for special-register ABI deltas between `SICI/VI` and `GFX9`.

## `sources/llvm-project/llvm/test/MC/AMDGPU/unknown-target-cpu.s`
- Purpose: Checks default behavior when no explicit `-mcpu` is given: common instructions still assemble, unsupported target-specific ones fail.
- Important symbols/config: Positive examples `v_cmp_lt_f32`, `v_cndmask_b32`, `v_lshr_b32`; negative example `v_mac_legacy_f32`.
- Dependencies: Default-subtarget selection in `llvm-mc`.
- Integration role: Prevents overly permissive or overly restrictive default target behavior in the assembler.
- Risks: Changing default feature sets can silently alter which instructions assemble without `-mcpu`.
- Study notes: Useful to identify the “generic AMDGCN” contract exposed by the MC layer.

## `sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count-diag.s`
- Purpose: Negative tests for `.amdhsa_user_sgpr_count` validation against implied SGPR usage and kernarg preload bounds.
- Important symbols/config: `.amdhsa_kernel` metadata directives, especially `queue_ptr`, `kernarg_preload_*`, `kernarg_size`, `accum_offset`, `next_free_*`.
- Dependencies: AMDHSA metadata assembler/parser and semantic validator for code object v4.
- Integration role: Guards code object metadata correctness before object emission; these are launch-ABI constraints, not instruction issues.
- Risks: Incorrect implied-count logic or preload bound checks can produce invalid kernels that only fail later at runtime/tooling stages.
- Study notes: The diagnostics are emitted at `.end_amdhsa_kernel`, meaning validation is deferred until kernel metadata is complete.

## `sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count-gfx1250.s`
- Purpose: Confirms accepted `.amdhsa_user_sgpr_count` values on `gfx1250` with code object v6.
- Important symbols/config: Three kernels check counts `8`, `31`, and `32` alongside minimal `next_free_*` declarations.
- Dependencies: AMDHSA metadata printer/parser for newer GPU generation and code object version.
- Integration role: Regression coverage for upper-range user SGPR count handling on a newer target.
- Risks: New-generation metadata limits can diverge from older assumptions; count `32` is the interesting boundary.
- Study notes: This is an acceptance/printer test, not a diagnostic one.

## `sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count.s`
- Purpose: Positive coverage for implied and explicit `.amdhsa_user_sgpr_count` computation, plus kernarg preload metadata.
- Important symbols/config: Shows how enabling user SGPR features contributes to implied counts (`private_segment_buffer`, `queue_ptr`, `kernarg_segment_ptr`, etc.); explicit counts can exceed implied counts.
- Dependencies: AMDHSA metadata logic, target feature string emission via `.amdgcn_target`.
- Integration role: Defines how assembler synthesizes or preserves user SGPR counts in code object metadata.
- Risks: Count derivation is ABI-sensitive; preload directives combine with SGPR counts and kernarg sizes, so partial validation bugs can slip through if only one dimension changes.
- Study notes: Compare the “all enabled” kernel (`15`) with smaller subsets to understand the count model.

## `sources/llvm-project/llvm/test/MC/AMDGPU/v_illegal-atomics.s`
- Purpose: Minimal encoding test for `v_illegal` on `gfx1030` and `gfx1100`.
- Important symbols/config: Confirms it encodes to all-zero bytes on both targets.
- Dependencies: Instruction table for newer GPUs and autogenerated checks.
- Integration role: Keeps placeholder/illegal opcode representation stable in MC output.
- Risks: Very small test surface, but important if reserved opcodes or decoder tables change.
- Study notes: Despite filename wording, visible content is only `v_illegal`, not atomics.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vcmpx-gfx10.s`
- Purpose: GFX10-specific checks for `v_cmpx_*` forms across `e32`, `e64`, `sdwa`, modifiers, and literal/immediate operands.
- Important symbols/config: Shows canonical opcode selection for `class`, `f16 sdwa`, `f32` with `clamp`, and `u32` compare forms.
- Dependencies: GFX10 VOPC/VOP3 encoding tables, SDWA parser, modifier handling.
- Integration role: Verifies that compare-with-exec-update (`cmpx`) instructions choose the right encoding variant and preserve modifiers.
- Risks: `cmpx` spans multiple encoding families; wrong variant selection can still print plausibly but encode incorrectly.
- Study notes: Good file for seeing when source syntax defaults to `e32` vs forces `e64`.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vinterp-fake16.s`
- Purpose: Tests interpolation instructions on GFX11+ when `-real-true16` is disabled, using “fake16” operand spelling/canonicalization.
- Important symbols/config: Covers `v_interp_p10/p2_f32`, plus f16/f16-rtz variants, with sign bits, `clamp`, and `wait_exp`.
- Dependencies: GFX11/GFX12/GFX13 interpolation encoders, feature flag `-mattr=-real-true16`, and operand printer.
- Integration role: Ensures assembler accepts legacy-style f16-ish syntax and emits correct encodings when true16 register submodes are not enabled.
- Risks: Same mnemonics exist in both fake16 and true16 worlds; operand interpretation/printer behavior can drift with feature-flag handling.
- Study notes: Compare with `vinterp.s` to see how `.l/.h` lane notation only appears under real true16 mode.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vinterp.s`
- Purpose: Positive encoding tests for GFX11+ interpolation instructions with `+real-true16`.
- Important symbols/config: Extends f32 interpolation with true16 lane selectors like `v1.l`, `v1.h`, result halves `v0.l/h`, `clamp`, signs, and `wait_exp`.
- Dependencies: Real-true16 operand parser, GFX11+/GFX12 encoding tables.
- Integration role: Documents exact register-lane semantics and encoding of true16 interpolation instructions.
- Risks: Lane-selector bits (`.l/.h`) are easy to mispack; same mnemonics in fake16 mode print similarly but mean different operand encodings.
- Study notes: The key delta from `vinterp-fake16.s` is explicit half-lane addressing in both source and destination operands.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vintrp-e64-err.s`
- Purpose: Negative tests for invalid operands on interpolation `e64` forms.
- Important symbols/config: Rejects scalar/immediate operands where VGPRs are required in `v_interp_p1_*`, `p1ll`, `p1lv`, and `p2` forms.
- Dependencies: Operand-class validation for interpolation instructions across `tonga`, `gfx900`, `gfx1010`.
- Integration role: Ensures stricter e64 operand typing for interpolation ops, which have unusual operand roles.
- Risks: If parser coercion widens accepted operand classes, illegal scalar/literal forms may start assembling silently.
- Study notes: The file is specifically about operand kinds, not attribute/channel syntax.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vintrp-err.s`
- Purpose: Negative parser/semantic tests for interpolation-slot and attribute syntax.
- Important symbols/config: Rejects invalid slots (`invalid_param_*`, `p-1`, `p1`, `foo`), malformed `attr` tokens, missing channels, and out-of-range attribute numbers like `attr33`.
- Dependencies: AMDGPU-specific interpolation operand parser.
- Integration role: Preserves user-facing diagnostics for a bespoke syntax family that is not generic assembly grammar.
- Risks: Lexer/parser changes can collapse these into generic errors, losing precise diagnostics that these tests expect.
- Study notes: Distinguish “invalid interpolation slot” from “invalid or missing interpolation attribute/channel” diagnostics.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vintrp.s`
- Purpose: Positive encoding coverage for classic interpolation instructions on SI and VI.
- Important symbols/config: Tests `v_interp_mov_f32`, `v_interp_p1_f32`, and `v_interp_p2_f32` with `p10/p20/p0` slots, `attrN.{x,y,z,w}`, and high attribute numbers like `attr32`.
- Dependencies: SI vs VI opcode tables (`c8` vs `d4` encodings) and interpolation operand parsing.
- Integration role: Baseline executable spec for legacy interpolation instruction forms before newer GFX11 `v_interp_*` family.
- Risks: Attribute-number/channel packing is compact and easy to misencode; SI/VI opcode-family split must remain stable.
- Study notes: Useful contrast with `vinterp*.s`: these are older `vintrp` forms with attribute syntax embedded directly.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop-err.s`
- Purpose: Negative tests for VOP constant-bus restrictions across VOP1/VOP2/VOP3/VOPC instruction families.
- Important symbols/config: Uses SGPRs, `vcc`, `exec`, `flat_scratch_*`, `m0`, `ttmp*`, literals, and special implicit-read instructions like `v_movreld_b32`, `v_div_fmas_*`, `v_addc_u32`, `v_cndmask_b32`.
- Dependencies: Operand legality checker aware of constant-bus rules and implicit operands.
- Integration role: Prevents assembler from accepting encodings that hardware cannot issue due to scalar-source bus limits.
- Risks: These constraints are subtle and instruction-form dependent; a generic operand legalization refactor can easily over-accept illegal combinations.
- Study notes: The introductory comments group cases by instruction family and implicit read behavior; that grouping explains why similar-looking operands are legal in one form and illegal in another.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop1-gfx9-err.s`
- Purpose: Negative tests around GFX9-only `v_swap_b32`.
- Important symbols/config: Rejects invalid immediates/SGPRs, wrong operand counts, unsupported `e64` spelling, and the pseudo `v_swap_codegen_pseudo_b32`.
- Dependencies: GFX9 instruction table and operand validator.
- Integration role: Protects a small but nonstandard VOP1 instruction whose accepted syntax is narrower than many other VOP ops.
- Risks: Because `v_swap_b32` is single-generation and unusual, it is easy for parser aliases or generic VOP1 logic to accept too much.
- Study notes: The file also documents that `v_swap_b32` has no `e64` form even though many VOP instructions do.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop1-gfx9.s`
- Purpose: Positive GFX9 coverage for VOP1 additions such as `v_cvt_norm_*`, `v_sat_pk_u8_i16`, `v_screen_partition_4se_b32`, and `v_swap_b32`.
- Important symbols/config: Uses inline/literal immediates, high SGPRs like `s101`, and `v255`; non-GFX9 targets are expected to reject all these ops.
- Dependencies: GFX9 VOP1 opcode table, literal/immediate handling, and target gating.
- Integration role: Documents the set of VOP1 instructions introduced or exposed on GFX9 and their accepted operand classes.
- Risks: Some tests rely on fallback spelling normalization (`v_swap_b32_e32` printing as `v_swap_b32`), which is brittle if naming policy changes.
- Study notes: Good reference for which VOP1 innovations arrived specifically with GFX9 rather than VI.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop1.s`
- Purpose: Large baseline suite for VOP1 encodings on SI/CI/VI, including conversions, math ops, special moves, and VI-only half-precision additions.
- Important symbols/config: Splits checks by `SICI`, `CI`, `VI`, `NOSI/NOSICI/NOVI`; also forces `e32` encoding on selected instructions and checks target gating for legacy/clamp/f16 instructions.
- Dependencies: VOP1 opcode tables, alias printer, target feature gating, and operand-class validation.
- Integration role: Core assembler conformance file for one-operand vector ALU instructions across major AMDGPU generations.
- Risks: Opcode numbers shift significantly between SI and VI; many lines also depend on mnemonic aliasing (`v_fract_f32`, `v_rcp_f32`, etc.), so table or printer changes can fan out widely.
- Study notes: Use this file as the primary map of VOP1 opcode evolution and of which f16/legacy instructions are VI-only.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop2-err.s`
- Purpose: Negative tests for VOP2 operand legality, mainly around carry-in/carry-out forms and literal support.
- Important symbols/config: Invalid uses of `v_add_i32`, `v_addc_u32`, `v_cndmask_b32`, and `v_mul_i32_i24` probe wrong SGPR tuple types, illegal literals, and unsupported literal positions.
- Dependencies: VOP2 operand validator and form-specific literal rules.
- Integration role: Keeps strict separation between `e32` and `e64` operand capabilities and protects special carry operand handling.
- Risks: Generic operand normalization can accidentally make tuple SGPRs or literals appear legal where instruction encodings cannot represent them.
- Study notes: The distinction between “invalid operand” and “literal operands are not supported” is intentional and worth preserving.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop2.s`
- Purpose: Broad positive coverage for VOP2/VOP2-derived instructions on SI/CI/VI, including floating-point, integer, carry, packed, readlane/writelane, and VI-only f16/u16 forms.
- Important symbols/config: Exercises `e32` vs `e64`, inline/literal immediates, SGPR vs VGPR sourcing, carry-out SGPR destinations (`vcc`/`s[0:1]`), and many mnemonic aliases.
- Dependencies: VOP2/VOP3 encoding tables, literal/immediate encoders, target feature gating, and alias printing.
- Integration role: Main executable specification for two-operand vector ALU instruction encoding and operand-form selection across generations.
- Risks: This file mixes truly VOP2-native encodings with instructions that switch to VOP3 on newer GPUs; opcode/form selection bugs can be subtle.
- Study notes: Watch for three recurring themes: SI-vs-VI opcode renumbering, `e32` vs `e64` operand flexibility, and VI-only half-precision/integer extensions.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-convert.s`
- Purpose: Tests mnemonic alias conversion/canonicalization between generic spellings and concrete VOP1/VOP2 encodings, plus VI-only half-precision aliases.
- Important symbols/config: Many instructions are written without `_e32` but checked as concrete `e32` forms; also includes literal/immediate normalization and special-register sources.
- Dependencies: Alias-selection logic in the assembler, target-specific opcode tables.
- Integration role: Ensures user-facing shorthand mnemonics lower to the expected encoding family and print canonically.
- Risks: Alias policy changes can alter printed mnemonics without changing bytes; these tests will catch such front-end drift.
- Study notes: This file is about spelling conversion, not new instruction semantics.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-errs.s`
- Purpose: Negative tests for VOP3 operand counts, unsupported literals, unsupported instructions, invalid modifiers, interpolation e64 misuse, and `ABS` bans in VOP3B.
- Important symbols/config: Covers `v_div_scale_*`, `v_mqsad_u32_u8`, compare `mul:` modifiers, interpolation e64 variants, and VOP3B restrictions on `ABS`.
- Dependencies: VOP3 parser/validator, modifier handling, target feature gating.
- Integration role: Protects complex VOP3 front-end rules that differ from VOP1/VOP2, especially for multi-source and comparison instructions.
- Risks: Modifier validation and interpolation-form gating are easy to regress when sharing parser code across instruction families.
- Study notes: The `mul:` diagnostics show that not all VOP3 instructions accept the same modifier space.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-gfx10.s`
- Purpose: GFX10-specific positive tests for `v_mad_i16` with half-precision inline/literal constants.
- Important symbols/config: Shows inline encoding for `-4.0`/`4.0` and literal encoding for `0x4400`/`0xc400`.
- Dependencies: GFX10 VOP3 table and immediate handling for half-precision integer MAD.
- Integration role: Regression guard for a newer instruction whose operand typing mixes integer semantics with half-like literal encoding.
- Risks: Immediate classification between inline constants and full literals is easy to mis-handle here.
- Study notes: Small file, but useful for observing how fp16-looking constants are accepted by an integer-named instruction.
