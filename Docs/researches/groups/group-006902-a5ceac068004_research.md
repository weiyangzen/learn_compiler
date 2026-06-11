## `sources/llvm-project/llvm/test/MC/AMDGPU/vop_sdwa.s`
- Purpose/config: exhaustive MC regression for AMDGPU SDWA VOP parsing/encoding using `llvm-mc` and `FileCheck` across SI/CI/VI/GFX9 via prefixes such as `GFX89`, `NOSICI`, `NOVI`, `NOGFX9`, and `NOVI`.
- Key coverage/integration/risk: exercises SDWA operand selectors (`dst_sel`, `src*_sel`, `dst_unused`), modifiers (`abs`, `neg`, `sext`), inline constants, scalar-register use, carry-out forms, OMod/clamp, literal rejection, and register-size validation; this is a high-surface integration test for assembler legality rules where architecture-specific defaults and constant-bus restrictions are easy regression points.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vopc-errs.s`
- Purpose/config: negative test ensuring `v_cmp_lt_f32_e32 s[0:1], v2, v4` is rejected under generic, Tahiti, and Tonga assembly runs.
- Key coverage/integration/risk: forces 32-bit VOPC encoding with a non-`vcc` result and checks the exact diagnostic location; protects operand-class validation in the AMDGPU MC parser.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vopc-vi.s`
- Purpose/config: VI-only acceptance test for many 16-bit VOPC compare opcodes on `fiji`, with Tahiti/Hawaii expected to reject them.
- Key coverage/integration/risk: maps individual mnemonics like `v_cmp_*_{f16,i16,u16}` and `v_cmpx_*` to exact E32 encodings while checking “instruction not supported” on older GPUs; useful study file for opcode-space expansion from CI/SI to VI.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vopc.s`
- Purpose/config: baseline VOPC encoding coverage for Tahiti (`SICI`) and Tonga (`VI`) using `-show-encoding`.
- Key coverage/integration/risk: checks generic compare forms across `f32/f64/i32/i64`, inline immediates, literals, SGPR/VGPR sources, max VGPR numbers, and forced `_e32` spelling; comments show remaining TODO gaps, so it is foundational rather than exhaustive.

## `sources/llvm-project/llvm/test/MC/AMDGPU/warnings.s`
- Purpose/config: warning-only regression for `v_floor_f64` with a non-exact 64-bit literal on `gfx900`.
- Key coverage/integration/risk: verifies the assembler warns that the literal cannot be encoded exactly and that low 32 bits will be zeroed; important for diagnostics quality around lossy immediate encoding.

## `sources/llvm-project/llvm/test/MC/AMDGPU/wave32.s`
- Purpose/config: dual-mode GFX10 test comparing `+wavefrontsize32` vs `+wavefrontsize64` acceptance, encodings, and diagnostics.
- Key coverage/integration/risk: focuses on wave-sensitive register semantics (`vcc_lo` vs `vcc`, scalar compare destinations, carry-out instructions, SDWA VOPC/VOP2 forms, and a noted TODO-GFX10 encoding mismatch); this protects mode-dependent operand validation and default operand insertion.

## `sources/llvm-project/llvm/test/MC/AMDGPU/wave_any.s`
- Purpose/config: same wavefront-sensitive instruction family as `wave32.s`, but assembled with both wave sizes enabled simultaneously and only positive checks.
- Key coverage/integration/risk: demonstrates canonicalization toward wave-size-agnostic encodings/pretty-printing, e.g. defaulting many forms to `vcc_lo`; useful study companion to `wave32.s` for “both modes allowed” behavior.

## `sources/llvm-project/llvm/test/MC/AMDGPU/wavesize-feature-unsupported-target.s`
- Purpose/config: regression that explicit wavefront-size attributes do not assert on targets that do not support the feature (`gfx1250`, `gfx900`) and that enabling both modes on `gfx1010` is accepted.
- Key coverage/integration/risk: uses simple `v_add_f64`, `v_cmp_eq_u32_e64`, and `v_cndmask_b32` cases to make sure unsupported feature flags degrade cleanly rather than crashing or misparsing.

## `sources/llvm-project/llvm/test/MC/AMDGPU/writelane_m0.s`
- Purpose/config: single-instruction cross-generation encoding test for `v_writelane_b32 v1, s13, m0` on GFX6/7/9/10/11/12.
- Key coverage/integration/risk: highlights backend-specific encoding changes for the `m0` source field between ISA generations; useful ABI/binary-tooling check because the mnemonic stays stable while bytes change.

## `sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-err.s`
- Purpose/config: negative coverage for XDL-style dot-product and packed-fmac instructions on `gfx906` and `gfx908`.
- Key coverage/integration/risk: distinguishes “instruction not supported on this GPU” from “sdwa variant not supported” for `v_dot2c_*`, `v_dot4c_*`, `v_dot8c_*`, and `v_pk_fmac_f16`; protects feature gating for newer matrix/dot instructions.

## `sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-gfx1011-gfx1012.s`
- Purpose/config: positive encoding coverage for `gfx1011`/`gfx1012` DPP and E32 XDL dot instructions.
- Key coverage/integration/risk: exercises `v_dot2c_f32_f16_*` and `v_dot4c_i32_i8_*` with quad permutes, row/bank masks, `bound_ctrl`, source neg/abs, and max VGPRs; main risk area is DPP modifier-bit encoding and canonical printback (`bound_ctrl:0` printing as `bound_ctrl:1`).

## `sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-gfx908.s`
- Purpose/config: large positive matrix for `gfx908`, `gfx90a`, and `gfx942` covering XDL dot-product and packed-FMAC instructions in E32, DPP, and E64 forms.
- Key coverage/integration/risk: spans `v_dot2c_*`, `v_dot4c_*`, `v_dot8c_*`, and `v_pk_fmac_f16` with DPP permutations, wave/row transforms, inline constants, special scalar sources (`src_scc`, `src_execz`, `flat_scratch_*`), modifiers, and output modifiers; this is a dense binary-encoding regression surface with many default-mask canonicalizations.

## `sources/llvm-project/llvm/test/MC/AMDGPU/xnack-mask.s`
- Purpose/config: register-availability test for `xnack_mask`, `xnack_mask_lo`, and `xnack_mask_hi`, negative on older/non-`xnack` targets and positive on `stoney -mattr=+xnack`.
- Key coverage/integration/risk: checks both availability and width correctness (`b64` vs `b32` forms); protects special-register namespace gating from silently accepting wrong-width operands.

## `sources/llvm-project/llvm/test/MC/ARM/2010-11-30-reloc-movt.s`
- Purpose/config: ARM object test for `movw`/`movt` relocation emission with `.eabi_attribute` metadata and a simple function `barf`.
- Key coverage/integration/risk: verifies `.rel.text` contains `R_ARM_MOVW_ABS_NC a`, `R_ARM_MOVT_ABS`, and `R_ARM_CALL foo`; this is directly relevant to linker-facing relocation correctness for split 32-bit symbol materialization.

## `sources/llvm-project/llvm/test/MC/ARM/2013-03-18-Br-to-label-named-like-reg.s`
- Purpose/config: parser regression where label `r1` must be treated as a symbol target in `bl r1`, not as the register operand form.
- Key coverage/integration/risk: tiny but important ambiguity test for identifier resolution in ARM assembly syntax.

## `sources/llvm-project/llvm/test/MC/ARM/CheckDataSymbol.s`
- Purpose/config: object-symbol test showing that data emitted after code (`nop` followed by `.zero 4`) creates a local `$d` symbol at offset `0x4`.
- Key coverage/integration/risk: protects MC symbolization of mixed code/data regions in `.text`, which downstream tools use for disassembly heuristics.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/1.s`
- Purpose/config: minimal input fixture with executable `.foobar` section (`"ax"`) containing `nop` and `.word 32`.
- Key coverage/integration/risk: exposes a mixed code/data executable section shape; useful as raw assembler input when section flags matter.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/2.s`
- Purpose/config: minimal input fixture with `.foobar` and empty flags, still containing `nop` and `.word 32`.
- Key coverage/integration/risk: contrasts with executable/writable variants to study section-flag effects on otherwise identical contents.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/3.s`
- Purpose/config: minimal input fixture with writable executable `.foobar,"aw"` and both `nop` and `.word 32`.
- Key coverage/integration/risk: useful for checking how MC preserves uncommon ARM section flag combinations.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/4.s`
- Purpose/config: data-only `.foobar` fixture with empty flags and a single `.word 32`.
- Key coverage/integration/risk: isolates pure data section behavior without executable content.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/5.s`
- Purpose/config: data-only writable `.foobar,"aw"` fixture with a single `.word 32`.
- Key coverage/integration/risk: complements `Inputs/4.s` by adding writability and no code bytes.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/6.s`
- Purpose/config: `.foo` fixture mixing multiple `.word` directives with `nop` instructions.
- Key coverage/integration/risk: useful as a raw mixed code/data layout input where symbolization, alignment, or disassembly boundary behavior can be observed.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/7.s`
- Purpose/config: writable `.foobar,"aw"` fixture with `.word 32` followed by `nop`.
- Key coverage/integration/risk: differs from other fixtures by ordering data before code, which is often the interesting edge for section-content interpretation.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/attr.s`
- Purpose/config: small metadata-only input with `.syntax unified`, `.cpu arm7tdmi`, and EABI attributes including Tag_conformance and Tag_CPU_arch.
- Key coverage/integration/risk: useful for attribute parsing/emission paths rather than instruction encoding.

## `sources/llvm-project/llvm/test/MC/ARM/Inputs/ident.s`
- Purpose/config: single `.ident "LLVM ARM Compiler"` fixture.
- Key coverage/integration/risk: isolates assembler handling of `.ident` directives and associated string emission.

## `sources/llvm-project/llvm/test/MC/ARM/Relocations/thumb-branch-out-of-range.s`
- Purpose/config: relocation-range diagnostic test for Thumb `bl`, with different reach limits depending on target support for Thumb2 or v8-M baseline behavior.
- Key coverage/integration/risk: uses large `.space` gaps and local/global labels to probe exact threshold cases in both forward and backward directions; protects range checking logic that is architecture-sensitive and easy to off-by-one.

## `sources/llvm-project/llvm/test/MC/ARM/Relocations/thumb-branch.s`
- Purpose/config: object/disassembly test for Thumb `bl`/`blx` relocations on `thumbv7a-linux-gnueabi`.
- Key coverage/integration/risk: verifies `R_ARM_THM_CALL` relocations at the right offsets for external `foo` and Thumb callees named `callee_thumb_low/high`; directly relevant to linker-consumable call relocation generation.

## `sources/llvm-project/llvm/test/MC/ARM/Windows/branch-reloc-offset.s`
- Purpose/config: COFF/Windows ARM test for branch relocations to private labels in same and different sections, plus explicit error cases under `ERR`.
- Key coverage/integration/risk: checks that relocations use zero addends, that private labels in other sections need `.def/.scl/.type/.endef`, and that non-zero symbol offsets are rejected; this guards Windows relocation model constraints rather than pure encoding.

## `sources/llvm-project/llvm/test/MC/ARM/Windows/invalid-relocation.s`
- Purpose/config: negative Windows incremental-linker-compatible test for `adr r0, invalid_relocation+1`.
- Key coverage/integration/risk: ensures unsupported relocation kinds are diagnosed instead of emitted into COFF, which matters for linker compatibility.

## `sources/llvm-project/llvm/test/MC/ARM/Windows/literals-comments.s`
- Purpose/config: parser/disassembly test for Windows ARM/Thumb comment handling with `@`, `;`, and immediates containing `#`.
- Key coverage/integration/risk: confirms comments do not corrupt instruction parsing and that semicolon-separated instructions survive; valuable for frontend syntax robustness, not ISA legality.

## `sources/llvm-project/llvm/test/MC/ARM/Windows/mov32t-range.s`
- Purpose/config: Windows Itanium COFF test for `movw`/`movt` against a far `.rdata` symbol after a 64 KiB buffer.
- Key coverage/integration/risk: verifies emission of a single `IMAGE_REL_ARM_MOV32T` relocation on the `movw` half plus correct encoded high-half value in `movt`; protects paired-relocation lowering and addend folding.

## `sources/llvm-project/llvm/test/MC/ARM/Windows/multiple-text-sections.s`
- Purpose/config: COFF section-property test with multiple `.text,"xr",one_only,*` sections and simple functions `a` and `b`.
- Key coverage/integration/risk: checks that all emitted `.text` sections retain code/Thumb/execute/read characteristics; relevant to COMDAT-like section handling.

## `sources/llvm-project/llvm/test/MC/ARM/Windows/text-attributes.s`
- Purpose/config: minimal Windows Thumb object test for default `.text` section flags.
- Key coverage/integration/risk: asserts alignment, code, 16-bit, execute, purgeable, and read characteristics for a `bx lr` function; useful baseline for COFF section attribute defaults.

## `sources/llvm-project/llvm/test/MC/ARM/Windows/thumb-attributes.s`
- Purpose/config: even smaller Windows Thumb section-attribute test.
- Key coverage/integration/risk: only checks `IMAGE_SCN_CNT_CODE` and `IMAGE_SCN_MEM_16BIT`, making it a focused guard on Thumb section classification.

## `sources/llvm-project/llvm/test/MC/ARM/align-fill-byte-zero.s`
- Purpose/config: regression for `.balign 0x10, 0` on ARM and Thumb, both assembly text and object disassembly.
- Key coverage/integration/risk: ensures an explicit fill byte of zero produces zero bytes instead of target-specific nop padding; important for binary reproducibility and exact fill semantics.

## `sources/llvm-project/llvm/test/MC/ARM/align_arm_2_thumb.s`
- Purpose/config: alignment-padding test when code is assembled as ARM target but emitted in Thumb mode (`.code 16`).
- Key coverage/integration/risk: verifies `.align 3` inserts Thumb `nop` padding before the next instruction; protects mode-aware padding choice.

## `sources/llvm-project/llvm/test/MC/ARM/align_thumb_2_arm.s`
- Purpose/config: alignment-padding test when code is assembled as Thumb target but emitted in ARM mode (`.code 32`).
- Key coverage/integration/risk: verifies `.align 3` inserts an ARM `nop`; complements the previous file by checking the opposite code-state transition.

## `sources/llvm-project/llvm/test/MC/ARM/aligned-blx.s`
- Purpose/config: Mach-O mixed ARM/Thumb branch test focused on `blx` alignment behavior.
- Key coverage/integration/risk: defines Thumb `_f1`, aligned ARM `_aligned`, and aligned Thumb caller `_test` to probe `Align(PC,4)` effects on `blx`; this is a classic binary-accuracy edge case for interworking calls.

## `sources/llvm-project/llvm/test/MC/ARM/arm-aliases.s`
- Purpose/config: alias canonicalization test for ARM data-processing instructions with zero shifts.
- Key coverage/integration/risk: confirms `lsl/lsr/asr/ror #0` print back as unshifted operands for `add/sub/eor/orr/and/bic`; protects pretty-print normalization and assembler/parser round-tripping.

## `sources/llvm-project/llvm/test/MC/ARM/arm-arithmetic-aliases.s`
- Purpose/config: alias-expansion test for two-operand arithmetic/logical forms and related conditional variants.
- Key coverage/integration/risk: checks that forms like `sub r2, #6` expand to `sub r2, r2, #6`, preserves predicates/condition codes, and includes `add r0, pc, #123` canonicalizing to `adr`; useful for operand-defaulting rules.

## `sources/llvm-project/llvm/test/MC/ARM/arm-branch-errors.s`
- Purpose/config: negative ARM-mode branch test for misaligned immediates such as `b #2`, `bl #2`, and `beq #2`.
- Key coverage/integration/risk: validates multi-note diagnostics distinguishing invalid ARM operands from Thumb-only requirements; mainly a frontend diagnostic-quality guard.

## `sources/llvm-project/llvm/test/MC/ARM/arm-branches.s`
- Purpose/config: positive ARM branch encoding test plus parser coverage for `$`-prefixed symbol names and `$`-introduced expressions.
- Key coverage/integration/risk: verifies legal ARM/BL/BEQ/BLX immediates, keeps `$foo`/`$4` symbol spelling intact, and allows whitespace-separated `$ expr`; useful for lexer/parser correctness more than relocation behavior.

## `sources/llvm-project/llvm/test/MC/ARM/arm-elf-relocation-diagnostics.s`
- Purpose/config: negative ELF relocation-size diagnostics for `target(sbrel)` in `.byte`, `.hword`, `.short`, and `.quad`.
- Key coverage/integration/risk: enforces that this relocated expression must be 32-bit; protects relocation-width validation before object emission.

## `sources/llvm-project/llvm/test/MC/ARM/arm-elf-relocations.s`
- Purpose/config: positive ELF relocation emission for `R_ARM_ABS8`, `R_ARM_ABS16`, and `R_ARM_SBREL32`.
- Key coverage/integration/risk: shows additive expressions with symbol plus bias and case-insensitive `sbrel/SBREL`; directly relevant to object-format correctness.

## `sources/llvm-project/llvm/test/MC/ARM/arm-elf-symver.s`
- Purpose/config: ELF `.symver` regression covering defined/undefined symbols, `@`, `@@`, and `@@@` forms, plus relocations and symbol table results.
- Key coverage/integration/risk: checks how aliased names like `bar1@zed`, `bar3@@zed`, `bar5@@zed`, and `g1@@zed` materialize and how relocations target section symbols vs undefined versioned symbols; this is linker/ABI-facing symbol-version behavior.

## `sources/llvm-project/llvm/test/MC/ARM/arm-it-block.s`
- Purpose/config: ARM-mode unified-syntax test where `it eq` is parsed but not emitted, leaving only `moveq`.
- Key coverage/integration/risk: protects mode-specific treatment of IT syntax and avoids erroneously encoding Thumb-only IT in ARM state.

## `sources/llvm-project/llvm/test/MC/ARM/arm-ldrd.s`
- Purpose/config: negative diagnostics for invalid `ldrd` register combinations and base/destination aliasing under `+v5te`.
- Key coverage/integration/risk: systematically checks “Rt must be even-numbered”, sequential pair requirements, `Rt` not being `r14`, and base register conflicts across multiple addressing forms; good study file for operand-constraint enforcement.

## `sources/llvm-project/llvm/test/MC/ARM/arm-load-store-multiple-deprecated.s`
- Purpose/config: warning/error regression for deprecated or invalid register lists in ARM load/store-multiple and push/pop instructions, with `--fatal-warnings` and v6/v7/v8 target variation.
- Key coverage/integration/risk: checks deprecation of `pc` in store lists, simultaneous `lr`+`pc` in loads, v7+ rejection of `sp` in `pop`, and a set of valid counterexamples; strong diagnostic-compatibility coverage.

## `sources/llvm-project/llvm/test/MC/ARM/arm-macho-calls.s`
- Purpose/config: Mach-O ARM object test for `bl` relocations to a local label and an external symbol.
- Key coverage/integration/risk: verifies the local call uses `ARM_RELOC_BR24 __text` while the external one targets `_elsewhere`; directly relevant to Mach-O relocation selection.

## `sources/llvm-project/llvm/test/MC/ARM/arm-memory-instructions-immediate.s`
- Purpose/config: ARM load/store immediate-expression test using local-label arithmetic like `(1b - 0b)` and `(0b - 1b)`.
- Key coverage/integration/risk: confirms symbolic expressions are folded into signed immediates for `ldr/ldrb/str/strb`, while a bare label operand in the error mode is rejected as an unsupported relocation; protects expression folding vs relocation fallback.


