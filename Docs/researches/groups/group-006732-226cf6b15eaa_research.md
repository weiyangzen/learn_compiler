## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb-sve-only.s`
MC regression for SVE-only `ld1sb` forms that the file explicitly marks as illegal in streaming mode. `RUN` lines depend on `llvm-mc`, `llvm-objdump`, and `FileCheck`; coverage spans scalar+vector (`sxtw`/`uxtw`) and vector+immediate forms, and guards exact encodings, `instruction requires: sve` for plain/`+sme`, and `<unknown>` fallback without SVE decoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb.s`
Positive encode/disassemble test for general `ld1sb` forms accepted with both `+sve` and `+sme`. Important visible cases are alias spellings (`z0.h` vs `{ z0.h }`), base `[x0]`, `mul vl` offsets, and scalar+scalar addressing (`[sp, x0]`, `[x10, x21]`); the risk is tight coupling to byte encodings and canonical disassembly spelling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh-diagnostics.s`
Negative parser/diagnostic coverage for `ld1sh`. It pins operand rules visible here: `.h` result width rejected, `mul vl` immediate limited to `[-8, 7]`, predicates restricted to `p0..p7`, scalar+scalar requiring `lsl #1`, scalar+vector shift/extend forms requiring `#1` where applicable, vector+immediate indices being multiples of 2 in `[0, 62]`, and `movprfx` adjacency being flagged as unpredictable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh-sve-only.s`
MC regression for `ld1sh` variants that require SVE but not SME/streaming mode. It covers scalar+vector addressing with `uxtw`/`sxtw` and `lsl #1`, plus vector+immediate forms up to `#62`; integration-wise this guards feature gating and exact opcode selection for the SVE-only decoder path.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh.s`
Positive `ld1sh` coverage for forms shared by SVE and SME. The visible matrix covers base `[x0]`, `mul vl` offsets for `.s`/`.d`, and scalar+scalar addressing with required `lsl #1`; study this file together with the diagnostics variant to see which shapes are legal versus merely similar-looking.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw-diagnostics.s`
Negative tests for `ld1sw` operand validation. The file fixes the visible rules: `.s` is an invalid result width, `mul vl` immediates stay in `[-8, 7]`, scalar+scalar requires `lsl #2`, scalar+vector forms require `#2` when shifted, vector+immediate indices must be multiples of 4 in `[0, 124]`, and `movprfx` before the instruction is rejected.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw-sve-only.s`
SVE-only encode/disassemble coverage for `ld1sw` forms excluded from SME/streaming mode. Key symbols are the `lsl #2`/`uxtw`/`sxtw` scalar+vector patterns and vector+immediate `#124`; the main risk is opcode-bit drift across very similar `ld1sw`/`ld1w` encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw.s`
Positive test for shared `ld1sw` forms under `+sve` and `+sme`. It exercises base, `mul vl`, and scalar+scalar `lsl #2` addressing, so its integration role is checking the assembler/disassembler contract for the non-SVE-only subset.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w-diagnostics.s`
Negative coverage for `ld1w` diagnostics. Visible constraints are `mul vl` immediates in `[-8, 7]`, predicate restriction to `p0..p7`, single-register vector lists only, scalar+scalar requiring `lsl #2`, scalar+vector rules around `uxtw`/`sxtw #2`, vector+immediate multiples of 4 in `[0, 124]`, and the `movprfx` unpredictability warning.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w-sve-only.s`
SVE-only regression for `ld1w` forms unavailable in SME/streaming mode. It emphasizes scalar+vector address generation for both `.s` and `.d` destinations and vector+immediate forms, with exact bytes and `<unknown>` disassembly checks acting as ABI-relevant guardrails for MC encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w.s`
Positive shared-form test for `ld1w` under SVE and SME. The file’s important visible cases are base loads, `mul vl` offsets, and scalar+scalar `lsl #2` addressing; its study value is as the legal counterpart to the stricter SVE-only and diagnostics files.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2b-diagnostics.s`
Negative diagnostic test for two-register `ld2b` loads. It nails down visible invariants: `mul vl` immediates must be multiples of 2 in `[-16, 14]`, scalar+scalar addressing forbids shifts, predicates must be `p0..p7`, the vector list must be exactly two sequential same-suffix `z` registers, and post-`movprfx` use is rejected.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2b.s`
Positive `ld2b` encode/disassemble coverage shared by SVE and SME. The file uses base-only, scalar+scalar, and `mul vl` forms, and the dependency chain (`llvm-mc` -> object -> `llvm-objdump` -> `FileCheck`) makes it a direct integration test for both parser and printer.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2d-diagnostics.s`
Negative diagnostics for `ld2d`. The same list-shape rules as `ld2b` apply, but scalar+scalar addressing here explicitly requires `lsl #3`; this file is wording-sensitive and will break on even small diagnostic text changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2d.s`
Positive coverage for `ld2d` forms accepted with `+sve` and `+sme`. Important visible symbols are the two-register lists, base `[x0]`, `mul vl` offsets, and scalar+scalar `lsl #3`; integration-wise it verifies canonical disassembly and raw opcode bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2h-diagnostics.s`
Negative test for `ld2h` validation. It encodes the expected `mul vl` multiple-of-2 range, `p0..p7` predicate restriction, exactly two sequential `.h` registers, and scalar+scalar addressing with required `lsl #1`; this is effectively operand-spec documentation in test form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2h.s`
Positive `ld2h` regression for SVE/SME-shared behavior. The legal surface visible here is base, `mul vl`, and scalar+scalar `lsl #1`, with the file acting as the successful-path pair to the diagnostics test.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2w-diagnostics.s`
Negative diagnostics for `ld2w`. The file checks multiple-of-2 `mul vl` offsets, required `lsl #2` in scalar+scalar mode, `p0..p7`, exact two-register sequential vector lists, and `movprfx` incompatibility; risks are diagnostic-message churn and aliasing changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2w.s`
Positive assembler/disassembler test for `ld2w` under `+sve` and `+sme`. Coverage is intentionally small but representative: base, `mul vl`, and scalar+scalar `lsl #2`, all tied to exact encodings and unknown-disassembly fallback when SVE is disabled.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3b-diagnostics.s`
Negative validation suite for three-register `ld3b`. It fixes visible rules around `mul vl` multiples of 3 in `[-24, 21]`, no-shift scalar+scalar addressing, `p0..p7`, and a vector list of exactly three sequential `.b` registers; the “same sequential stride” diagnostic is a key parser behavior here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3b.s`
Positive `ld3b` encoding/disassembly test shared by SVE and SME. The printer canonicalizes lists like `{ z0.b, z1.b, z2.b }` into range syntax `{ z0.b - z2.b }`, so this file guards not just encoding but printer normalization and `mul vl` offset handling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3d-diagnostics.s`
Negative `ld3d` coverage. The same three-register-list rules apply, but scalar+scalar addressing requires `lsl #3`; this file is mainly about parser rejection paths and stable diagnostic text.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3d.s`
Positive test for shared `ld3d` forms. It validates range-style disassembly, base loads, `mul vl` offsets, and scalar+scalar `lsl #3`; the integration role is broad MC regression across parser, encoder, and disassembler.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3h-diagnostics.s`
Negative diagnostics for `ld3h`. Visible constraints are the multiple-of-3 `mul vl` range, required `lsl #1` scalar+scalar mode, `p0..p7`, three sequential `.h` registers, and rejection of non-sequential lists or `movprfx` adjacency.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3h.s`
Positive `ld3h` test for SVE/SME. Besides ordinary base and `mul vl` cases, it includes a wraparound list `{ z30.h, z31.h, z0.h }`, which is the most important study note because it proves the parser/printer accept cyclic sequential register ჯგუფs.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3w-diagnostics.s`
Negative parser coverage for `ld3w`. The file pins multiple-of-3 `mul vl` limits, `lsl #2` scalar+scalar addressing, three-register sequential-list rules, restricted predicates, and `movprfx` rejection; it is a spec lock for operand-shape diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3w.s`
Positive `ld3w` encode/disassemble regression. It verifies canonical range printing, base and `mul vl` addressing, scalar+scalar `lsl #2`, and exact opcode bytes under SVE/SME-enabled assembly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4b-diagnostics.s`
Negative diagnostics for four-register `ld4b`. Visible parser rules are `mul vl` multiples of 4 in `[-32, 28]`, no-shift scalar+scalar addressing, `p0..p7`, exactly four sequential `.b` registers, explicit “invalid number of vectors” rejection, and the `movprfx` unpredictability diagnostic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4b.s`
Positive `ld4b` regression shared by SVE and SME. It checks base, scalar+scalar, and `mul vl` encodings, plus canonical disassembly of four-register ranges; this is printer-sensitive because the output compresses lists to `{ zN.b - zM.b }`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4d-diagnostics.s`
Negative validation for `ld4d`. The same four-register-list rules apply, with scalar+scalar requiring `lsl #3`; important study notes are the distinct diagnostics for wrong vector count, mismatched suffixes, and non-sequential stride.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4d.s`
Positive SVE/SME-shared `ld4d` coverage. The file’s visible surface is base loads, `mul vl`, scalar+scalar `lsl #3`, and range-style printing; exact bytes make it a low-level regression against accidental opcode-table changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4h-diagnostics.s`
Negative diagnostics for `ld4h`. It locks down multiple-of-4 `mul vl` ranges, `lsl #1` scalar+scalar addressing, `p0..p7`, four sequential `.h` registers, wrong-count rejection, and `movprfx` incompatibility.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4h.s`
Positive `ld4h` regression for SVE and SME. Besides standard base/`mul vl`/scalar+scalar coverage, it includes wraparound list `{ z31.h, z0.h, z1.h, z2.h }`, which is the key edge case proving cyclic sequential register handling for four-element lists.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4w-diagnostics.s`
Negative parser coverage for `ld4w`. The visible rules are multiple-of-4 `mul vl` offsets, required `lsl #2` scalar+scalar mode, `p0..p7`, exactly four sequential `.s` registers, and rejection of wrong counts or non-sequential stride; diagnostic wording is the brittle part.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4w.s`
Positive encode/disassemble test for `ld4w` shared across SVE and SME. It covers base, `mul vl`, scalar+scalar `lsl #2`, and canonical range printing, providing the legal-path complement to the diagnostics file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1b-diagnostics.s`
Negative diagnostics for first-fault byte loads `ldff1b`. It validates `p0..p7`, scalar+scalar base+index without shift, scalar+vector rules for `.s` and `.d` destinations, vector+immediate bounds `[0, 31]`, and `movprfx` rejection; this file mainly documents the operand grammar for first-fault addressing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1b.s`
Positive SVE-only coverage for `ldff1b`; plain AArch64 and `+sme` must reject it. Visible legal shapes include base `sp`, explicit `xzr` aliases folding back to `[sp]`, scalar+scalar byte-index addressing for `.h/.s/.d`, scalar+vector `uxtw`/`sxtw` forms, and vector+immediate `#31`; the risk is confusion with the similarly named non-first-fault `ld1b` family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1d-diagnostics.s`
Negative parser test for `ldff1d`. It rejects `.b/.h/.s` result widths, limits predicates to `p0..p7`, requires scalar+scalar `lsl #3`, enforces scalar+vector shift/extend `#3`, constrains vector+immediate indices to multiples of 8 in `[0, 248]`, and bans `movprfx` adjacency.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1d.s`
Positive SVE-only regression for `ldff1d`. Important visible cases are `[sp]` vs `[sp, xzr, lsl #3]` aliasing, scalar+scalar `lsl #3`, scalar+vector `.d` with `lsl/uxtw/sxtw #3`, and vector+immediate `#248`; this integrates the full MC pipeline for the widest first-fault element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1h-diagnostics.s`
Negative diagnostics for `ldff1h`. It rejects `.b`, restricts predicates, requires scalar+scalar `lsl #1`, validates scalar+vector `#1` shift/extend forms, constrains vector+immediate indices to even values in `[0, 62]`, and checks `movprfx` unpredictability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1h.s`
Positive SVE-only test for `ldff1h`. The legal surface visible here includes `[sp]` and `[sp, xzr, lsl #1]` aliasing, scalar+scalar `.h/.s/.d`, scalar+vector `.s`/`.d` with `uxtw`/`sxtw` and `lsl #1` where valid, plus vector+immediate `#62`; study it with the diagnostics file to separate allowed widening results from rejected ones.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sb-diagnostics.s`
Negative diagnostics for signed-byte first-fault loads `ldff1sb`. The file rejects `.b` results, enforces `p0..p7`, scalar+scalar no-shift indexing, scalar+vector rules without explicit `lsl`, vector+immediate bounds `[0, 31]`, and `movprfx` adjacency errors.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sb.s`
Positive SVE-only `ldff1sb` coverage. Important visible shapes are sign-extending results into `.h/.s/.d`, `[sp]` vs `[sp, xzr]` aliasing, scalar+scalar indexing, scalar+vector `uxtw`/`sxtw`, and vector+immediate `#31`; this is the first-fault signed-load analogue of `ldff1b`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sh-diagnostics.s`
Negative diagnostics for signed-halfword first-fault loads. It rejects `.h` results, restricts predicates, requires scalar+scalar `lsl #1`, validates scalar+vector `#1` shifts, constrains vector+immediate indices to even values in `[0, 62]`, and rejects `movprfx` sequencing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sh.s`
Positive SVE-only `ldff1sh` regression. Visible legal results are `.s` and `.d`, with base, scalar+scalar `lsl #1`, scalar+vector `uxtw`/`sxtw #1`, and vector+immediate `#62`; exact encodings and feature-gating checks make it a narrow but important MC conformance test.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sw-diagnostics.s`
Negative parser coverage for signed-word first-fault loads `ldff1sw`. The file rejects `.s`, enforces `p0..p7`, requires scalar+scalar `lsl #2`, requires scalar+vector `#2`, constrains vector+immediate indices to multiples of 4 in `[0, 124]`, and checks `movprfx` rejection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sw.s`
Positive SVE-only coverage for `ldff1sw`. It validates base and alias forms, scalar+scalar `lsl #2`, scalar+vector `.d` with `lsl/uxtw/sxtw #2`, and vector+immediate `#124`; integration-wise it protects the sign-extending first-fault word-load encoding path.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1w-diagnostics.s`
Negative diagnostics for `ldff1w`. It rejects `.b/.h`, restricts predicates to `p0..p7`, requires scalar+scalar `lsl #2`, enforces scalar+vector `uxtw`/`sxtw #2` for `.s` and `lsl|uxtw|sxtw #2` for `.d`, constrains vector+immediate indices to multiples of 4 in `[0, 124]`, and rejects `movprfx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1w.s`
Positive SVE-only `ldff1w` regression. Visible legal results are `.s` and `.d`, with base `[sp]`, `[sp, xzr, lsl #2]` aliasing, scalar+scalar `lsl #2`, scalar+vector addressing, and vector+immediate `#124`; the file also shows the two result widths share much of the addressing grammar but not the same encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1b-diagnostics.s`
Negative diagnostics for non-fault byte loads `ldnf1b`. It pins `mul vl` immediate range `[-8, 7]`, `p0..p7` predicates, single-register vector-list syntax, and `movprfx` rejection; unlike widening families, the visible destination widths `.b/.h/.s/.d` are all exercised as legal result classes elsewhere in this file set.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1b.s`
Positive SVE-only coverage for `ldnf1b`. The test enumerates `.b/.h/.s/.d` destinations, base `[x0]`, and `mul vl` offsets for each width, making it the main legal-surface reference for non-fault byte loads.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1d-diagnostics.s`
Negative diagnostics for `ldnf1d`. The visible rules are narrow: `mul vl` offsets in `[-8, 7]`, predicates restricted to `p0..p7`, single-register vector-list syntax, and `movprfx` unpredictability; this is mostly a parser-safety net rather than a broad semantic test.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1d.s`
Positive SVE-only test for `ldnf1d`. It covers the base form and `mul vl` offsets for `.d` results only, with exact bytes and disabled-SVE disassembly fallback checked end to end.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1h-diagnostics.s`
Negative diagnostics for `ldnf1h`. It fixes the allowed `mul vl` range for `.h/.s/.d` results, the `p0..p7` predicate restriction, single-register vector-list syntax, and the `movprfx` hazard; this is the non-fault analogue of the `ldff1h` diagnostics but with simpler addressing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1h.s`
Positive SVE-only regression for `ldnf1h`. Visible legal results are `.h/.s/.d`, each with base `[x0]` and `mul vl` offset forms; the file’s role is primarily opcode-table and feature-gating coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sb-diagnostics.s`
Negative diagnostics for signed-byte non-fault loads `ldnf1sb`. It rejects `.b`, constrains `mul vl` offsets to `[-8, 7]`, restricts predicates to `p0..p7`, requires single-register lists, and rejects `movprfx` sequencing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sb.s`
Positive SVE-only `ldnf1sb` coverage. The file shows sign-extending results into `.h/.s/.d`, with base and `mul vl` addressing; study it as the non-fault counterpart to `ldff1sb`, but without scalar+vector or vector+immediate addressing variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sh-diagnostics.s`
Negative diagnostics for signed-halfword non-fault loads `ldnf1sh`. It rejects `.h`, enforces `mul vl` range `[-8, 7]`, restricts predicates, requires single-register lists, and checks `movprfx` unpredictability wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sh.s`
Positive SVE-only `ldnf1sh` regression. Visible legal results are `.s` and `.d`, using only base `[x0]` and `mul vl` offsets; the file is small but important because it distinguishes valid widening result widths from the invalid `.h` tested in diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sw-diagnostics.s`
Negative diagnostics for signed-word non-fault loads `ldnf1sw`. It rejects `.s`, constrains `mul vl` offsets to `[-8, 7]`, requires `p0..p7`, expects a single-register list, and flags `movprfx` adjacency as unpredictable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sw.s`
Positive SVE-only coverage for `ldnf1sw`. Only `.d` results are legal here, with base and `mul vl` forms checked through encoding, disassembly, and feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1w-diagnostics.s`
Negative diagnostics for non-fault word loads `ldnf1w`. The file enforces `mul vl` range `[-8, 7]`, `p0..p7`, single-register list syntax, and `movprfx` rejection for both `.s` and `.d` result families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1w.s`
Positive SVE-only `ldnf1w` regression. It covers both `.s` and `.d` results with base and `mul vl` addressing, acting as the legal-path counterpart to the diagnostics file and protecting exact opcode bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1b-diagnostics.s`
Negative diagnostics for non-temporal byte loads `ldnt1b`. Beyond the `mul vl` range and `p0..p7` restriction, the key visible rule is result typing: `.b` is valid, while `.h` is an invalid width and `.s/.d` are invalid operands; vector-list misuse and `movprfx` hazards are also covered.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1b.s`
Positive `ldnt1b` test accepted under both `+sve` and `+sme`. It validates base `[x0]`, `mul vl` offsets, and scalar+scalar no-shift addressing for `.b` only, making it the successful-path proof of the result-type restrictions enforced in diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1d-diagnostics.s`
Negative diagnostics for non-temporal doubleword loads `ldnt1d`. It rejects `.b/.h/.s` results, enforces `mul vl` range `[-8, 7]`, restricts predicates and vector-list shape, and rejects `movprfx` before the scalar+scalar `lsl #3` form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1d.s`
Positive `ldnt1d` regression shared by SVE and SME. Visible legal cases are base `[x0]`, `mul vl` offsets, and scalar+scalar `lsl #3` indexing, with exact encodings and unknown-disassembly checks covering parser, encoder, and decoder integration.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1h-diagnostics.s`
Negative diagnostics for non-temporal halfword loads `ldnt1h`. It constrains `mul vl` offsets to `[-8, 7]`, allows only `.h` results, requires `p0..p7`, rejects malformed vector-list syntax, and flags `movprfx` before the scalar+scalar `lsl #1` form; as shown here, this file is purely parser/diagnostic coverage with no positive companion in the prompt.
