## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-gfx9.s`
- **Purpose:** Large MC regression suite for GFX9-only VOP3/VOP3P-era AMDGPU instructions, especially new half/packed/int forms, `op_sel` handling, literal/immediate encodings, and GPU-specific rejection paths.
- **Important symbols/configuration:** `RUN` lines compare `tahiti`, `hawaii`, `tonga`, and `gfx900`; check prefixes `SICI`, `VI`, `GFX9`, `NOGCN`, `NOSICI`, `NOVI`, `NOGFX9` encode both positive assembly/disassembly expectations and exact error text. The file heavily exercises `op_sel`, `clamp`, `high`, neg/abs modifiers, packed conversions, interpolation ops, and carry/co variants like `v_addc_co_u32`.
- **Dependencies:** Depends on `llvm-mc` AMDGPU assembler/disassembler behavior and `FileCheck` line-relative diagnostics (`[[@LINE-…]]`). Encodings are ABI/tooling relevant because they pin exact opcode bytes and operand modifier bit placement.
- **Integration role:** Acts as a cross-generation contract for when instructions appeared, when operand forms became legal, and how GFX9 renamed or split older VI functionality. It also checks register-size validation regressions for wide operands near the end.
- **Risks:** Very brittle by design: exact encodings, exact diagnostic wording, and relative line checks all break on opcode table, parser, or wording changes. There is duplicated/near-duplicated `op_sel` coverage for interpolation instructions, so bulk edits can silently desync expected aliases.
- **Study notes:** The file is a map of GFX9 feature deltas: GFX9 accepts many `op_sel` forms rejected on VI, while some “legacy” f16 ops remain VI-only aliases. It is also useful for learning constant handling distinctions between inline constants, literals, scalar operands, and GPU-specific clamp legality.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-literal-gfx1250.s`
- **Purpose:** Focused literal-operand test matrix for GFX1250 VOP3-family instructions, including round-trip disassembly and literal uniqueness/constant-bus restrictions.
- **Important symbols/configuration:** `RUN` lines use `-mcpu=gfx1250 -mattr=+real-true16`; prefixes `GFX1250` and `GFX1250-ERR` separate valid encodings from parser/semantic failures. The repeated rule under test is “only one unique literal operand is allowed,” even when the same literal appears in multiple operand positions.
- **Dependencies:** Uses `llvm-mc`, `%extract-encodings`, and a second `llvm-mc -disassemble` pass, so this file checks both assembly emission and disassembly spelling. It also depends on real-true16 mode for low-half operand spellings like `v0.l`.
- **Integration role:** Pins GFX1250 opcode numbers and operand encodings that differ from earlier generations, and verifies that literal reuse, sign/abs modifiers, and packed low-half syntax survive assembler/disassembler round-trip.
- **Risks:** Error tests are sensitive to column numbers and exact restriction wording. The file mixes inline-constant cases with literal-extension cases, so backend changes in literal-vs-inline selection can require widespread updates.
- **Study notes:** Useful patterns here are repeated same-literal acceptance, different-literal rejection, and constant-bus rejection when a literal and multiple SGPR sources compete. GFX1250 also shows more aggressive e32/e64 form differences for some 64-bit instructions than older files.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-literal.s`
- **Purpose:** Cross-generation literal-operand coverage for VOP3 instructions on `gfx900`, `gfx1010`, and `gfx1250`, with GFX9 mostly serving as the “literals not supported here” baseline.
- **Important symbols/configuration:** `RUN` lines set `gfx1010 -mattr=+wavefrontsize64` and `gfx1250 -mattr=+wavefrontsize64,-real-true16`; prefixes `GFX9`, `GFX10`, `GFX1250`, and matching `*-ERR` drive per-generation expectations. Many tests compare identical source syntax across generations to show changed opcodes or changed legality.
- **Dependencies:** Depends on assembler, disassembler, `%extract-encodings`, and exact diagnostic text. The test is also tied to wavefront-size and true16 mode because those change available operand spellings and opcode families.
- **Integration role:** Serves as the general literal policy regression suite for VOP3, documenting that GFX10+ permit VOP3 literals under a “single unique literal” rule while GFX9 generally rejects them.
- **Risks:** Mixed semantic axes make maintenance tricky: a failure may come from generation support, literal encoding, constant bus restrictions, or opcode renumbering. Because the same mnemonic can map to different encodings across GFX10 and GFX1250, backend refactors can create broad churn.
- **Study notes:** This file is best read as a policy matrix: same literal repeated is allowed, different literals are rejected, and some instructions disappear entirely on GFX1250 (`v_mad_legacy_f32`). It also exposes generational opcode drift for the same semantic instruction.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-modifiers-err.s`
- **Purpose:** Negative parser/semantic tests for malformed VOP3 modifier syntax and invalid modifier combinations.
- **Important symbols/configuration:** Single `RUN` line targets `tonga`; checks intentionally expect failures like `failed parsing operand`, “expected 'neg' modifier,” invalid literal/modifier combinations on `v_ceil_f64_e32`, and garbage output modifier text like `noXXXclamp`.
- **Dependencies:** Only assembler diagnostics matter here; `FileCheck` matches precise error columns and messages.
- **Integration role:** Guards parser edge cases so future grammar cleanups do not accidentally accept malformed modifier spellings or illegal e32 literal/modifier combinations.
- **Risks:** Extremely wording-sensitive. If parser recovery improves or messages are normalized, this file will need updates even if semantics stay correct.
- **Study notes:** The interesting distinction is syntactic failure versus semantic invalidity: some inputs fail token parsing, while others parse but violate encoding constraints.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-modifiers.s`
- **Purpose:** Positive coverage for VOP1/VOP2/VOP3 modifier semantics on `tonga`, especially inline constants, literal fallback, neg/abs normalization, and output modifiers like `clamp`, `mul:2`, `div:2`.
- **Important symbols/configuration:** One `RUN` line with `FileCheck`; comments explain normalization rules such as `abs(1/(2*pi))` collapsing to the same inline constant, or VOP1 requiring literal fallback where VOP3 can encode modifiers on inline constants.
- **Dependencies:** Depends on assembler canonicalization and exact encodings, not just acceptance. It covers f16/f32/f64, compare ops, cube ops, and scalar-input conversion ops where output modifiers occupy control bits.
- **Integration role:** Documents how the MC layer canonicalizes modifier expressions and chooses between e32 inline-constant forms, e32 literal forms, and forced e64 forms.
- **Risks:** This test couples syntax normalization with encoding selection, so changes in pretty-printing or cost heuristics can cascade. Comments note nuanced cases where literal rules differ between VOP1 and VOP3.
- **Study notes:** This is the clearest file for understanding AMDGPU modifier semantics: VOP3 can represent neg/abs on inline constants directly, while simpler encodings sometimes need literal materialization or promotion to e64.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-vop1-nosrc.s`
- **Purpose:** Regression test for no-source VOP1 instructions forced into e64 spelling/encoding, currently marked as known-broken.
- **Important symbols/configuration:** Targets `tahiti` and `tonga`, but the whole file is `XFAIL: *`. Comments note a known printing issue: assembler/disassembler should print `_e64` suffixes consistently, and this file exists until `vop3.s` can absorb the fixed behavior.
- **Dependencies:** Uses `llvm-mc` and `FileCheck`, but primarily as a placeholder around printer behavior for `v_nop_e64` and `v_clrexcp_e64`.
- **Integration role:** Tracks an unresolved MC/disassembly presentation bug, not a stable feature contract.
- **Risks:** Because it is globally XFAILed and explicitly temporary, it can hide regressions or drift indefinitely unless someone removes it after the printer fix.
- **Study notes:** Treat this as debt documentation. The real semantic coverage for these instructions is duplicated more usefully in `vop3.s`.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3.s`
- **Purpose:** Broad foundational test suite for VOP3 encoding on pre-GFX9 generations, covering VOPC/VOP1/VOP2/VOP3 forms, modifiers, legacy f16/f32 behavior, integer clamp support, and interpolation instructions.
- **Important symbols/configuration:** `RUN` lines span `tahiti`, `hawaii`, `tonga`, and `gfx810`; prefixes `SICI`, `CI`, `VI`, `NOSI`, `NOCI`, `NOVI`, `NOSICI` encode generation-specific opcode numbers and rejection messages. The file also documents known printing quirks for `v_nop_e64`/`v_clrexcp_e64`.
- **Dependencies:** Depends on `llvm-mc` assembler/disassembler plus exact error strings. Encodings here are especially valuable because the same mnemonic often maps to different opcodes between SI/CI and VI.
- **Integration role:** This is the main pre-GFX9 VOP3 compatibility matrix, anchoring when instructions first appear, how modifiers are encoded, and when e64 forms are valid or explicitly unsupported.
- **Risks:** High maintenance cost: it mixes many instruction classes, multiple generations, alias spellings, and both success/failure checks. Relative-line diagnostics and generation-specific aliases make automated opcode refactors noisy.
- **Study notes:** Read it in blocks. Early sections teach VOPC/VOP1/VOP2 modifier encoding; later sections cover VI-only half/interpolation instructions and integer-clamp rules. It is effectively the canonical “old GCN VOP3 behavior” reference in this subset.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3p-err.s`
- **Purpose:** Negative tests for packed VOP3P modifier syntax and operand legality on `gfx900`.
- **Important symbols/configuration:** Exercises malformed `op_sel` lists, invalid values, unfinished parser TODOs, illegal reuse of regular `neg`/`abs` modifiers on packed instructions, and constant bus restriction failures with SGPR pairs.
- **Dependencies:** Pure assembler diagnostic coverage via `llvm-mc` and `FileCheck`.
- **Integration role:** Protects the specialized VOP3P parser, which has distinct modifier grammar (`op_sel`, `op_sel_hi`, `neg_lo`, `neg_hi`) from normal VOP3 instructions.
- **Risks:** Several `FIXME` comments acknowledge missing diagnostics, so the file intentionally does not fully specify desired behavior yet. That makes it a partial contract rather than complete coverage.
- **Study notes:** The key takeaway is that packed instructions do not share normal input modifier syntax; they use per-half selection/negation fields and stricter constant-bus rules.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3p.s`
- **Purpose:** Positive encoding coverage for GFX9 packed VOP3P instructions and their packed-lane modifiers.
- **Important symbols/configuration:** Tests `op_sel`, `op_sel_hi`, `neg_lo`, `neg_hi`, and `clamp` on `v_pk_*` mnemonics, especially `v_pk_add_u16` and `v_pk_fma_f16`. Encodings show which modifier combinations are canonicalized away versus emitted into control bits.
- **Dependencies:** Uses `llvm-mc` and `FileCheck` exact encodings. This is ABI/tooling relevant because packed-lane modifier bits are encoded densely into the instruction control bytes.
- **Integration role:** Defines the canonical textual/bit-level contract for VOP3P assembly on GFX9, complementing `vop3p-err.s` by showing accepted syntax and canonical printing.
- **Risks:** Because some default modifier combinations print as if omitted, printer canonicalization changes can ripple through many checks. Packed modifier fields are easy to break during backend refactors because one bit flip changes multiple logical behaviors.
- **Study notes:** This file is best used to decode control-byte semantics: `op_sel` chooses low/high halves per source, `op_sel_hi` affects destination high-half behavior, and `neg_lo`/`neg_hi` negate individual halves independently.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop_dpp.s`
- **Purpose:** Exhaustive DPP (Data Parallel Primitives) operand/modifier coverage across VI and GFX9, including valid encodings, unsupported generations, parser validation, and many opcode families that admit DPP forms.
- **Important symbols/configuration:** `RUN` lines target `tonga`, `gfx900`, `tahiti`, and `bonaire`; prefixes `VI`, `GFX9`, `VI9`, `GCN`, `NOSI`, `NOCI`, `NOVI`, `NOGFX9`, `NOSICI` express generation-specific support. Core DPP fields under test are `quad_perm`, `row_shl`, `row_shr`, `row_ror`, `wave_*`, `row_bcast`, `row_mask`, `bank_mask`, and `bound_ctrl`.
- **Dependencies:** Depends on exact MC encoding of DPP control words and on precise rejection of illegal immediates, SGPR operands, wide-register operands, or unsupported instruction families. Many tests also pin canonical `bound_ctrl` behavior where `0` and `1` both encode as `1`.
- **Integration role:** This is the central DPP conformance suite, spanning parser, semantic checks, opcode eligibility, and generation support. It effectively documents which VOP1/VOP2 forms gained DPP variants and which remain forbidden.
- **Risks:** Very broad and fragile. Small parser or printer changes can affect hundreds of checks, and the mix of supported/unsupported cases across VI and GFX9 makes false assumptions easy during backend cleanup.
- **Study notes:** The file teaches three separate rulesets: DPP control encoding itself, per-instruction eligibility for DPP lowering, and operand-class restrictions unique to DPP forms. The later register-size regression block shows DPP still enforces scalar-width correctness.

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop_dpp_expr.s`
- **Purpose:** Small expression-evaluation companion to `vop_dpp.s`, proving that assembler expressions are accepted inside DPP control operands.
- **Important symbols/configuration:** Defines simple constants `zero`, `one`, `two` and uses arithmetic in `quad_perm`, `row_shl`, `row_shr`, `row_ror`, `wave_*`, `row_bcast`, `row_mask`, `bank_mask`, and `bound_ctrl`.
- **Dependencies:** Relies on `llvm-mc` expression folding before DPP operand validation, plus `FileCheck` exact canonical encodings.
- **Integration role:** Guards the parser/evaluator boundary so DPP operands are not limited to raw literals.
- **Risks:** Small but precise; if expression folding or operand normalization changes, every line likely changes. The `bound_ctrl:1-1` case also reinforces the special “encoded as 1” behavior from the main DPP file.
- **Study notes:** This file is mainly about parser convenience, not new instruction semantics. It is useful when studying how symbolic arithmetic feeds into AMDGPU-specific operand parsers.
