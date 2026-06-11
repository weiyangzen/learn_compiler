## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sub.s`
- Purpose: PA-RISC 1.1 assembler coverage for register-register subtract-family instructions and condition completers.
- Important symbols/configuration: `.level 1.1`, `.code`, `.align 4`; exercises `sub`, `subo`, `subb`, `subbo`, `subt`, `subto` plus completers like `= < <= << <<= sv od tr <> >= > >>= >> nsv ev`, and option orderings with `tsv`, `b`, `tc`.
- Dependencies/integration: Input for the HPPA GAS opcode parser/encoder; relies on backend handling of completer permutations, including reordered forms such as `sub,tsv,b,...`.
- Risks/study notes: No corner-value registers/immediates are used; the value is in syntax coverage and completer normalization, especially multiple-completer order handling.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sub2.s`
- Purpose: PA2.0 extension coverage for `sub` forms using `*`, `db`, `tc`, and `tsv` completers, plus a targeted regression noted as PR gas/11395.
- Important symbols/configuration: `.LEVEL 2.0`; tests `sub,*...`, `sub,db,*...`, `sub,tc,*...`, and unconditional `sub` / `sub,db` on `%r1,%r1,%r1`.
- Dependencies/integration: Validates PA2.0-only parse/encoding paths in the HPPA backend.
- Risks/study notes: Focus is mostly on completer syntax, not arithmetic behavior; the PR block suggests prior width/encoding confusion between 32-bit and 64-bit unconditional `sub`.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/subi.s`
- Purpose: Immediate subtract coverage for `subi` and `subio`.
- Important symbols/configuration: Uses immediate `123` with the same compare/overflow completer matrix as `sub.s`; also tests `subi,tsv`.
- Dependencies/integration: Exercises immediate-field parsing and instruction selection for subtract-immediate encodings.
- Risks/study notes: Only one immediate is used, so boundary encoding cases are not covered; useful primarily for completer acceptance on immediate forms.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/system.s`
- Purpose: Basic system-instruction syntax coverage for PA-RISC 1.1.
- Important symbols/configuration: `.level 1.1`; covers privileged/system ops such as `break`, `rfi`, `rfir`, `ssm`, `rsm`, `mtsm`, `ldsid`, `mtsp`, `mtctl`, `mfsp`, `mfctl`, `sync`, `syncdma`, `diag`, probe instructions, `lpa`, `lci`, and TLB insert/purge forms.
- Dependencies/integration: Validates register classes (`%sr*`, `%cr*`) and system-op operand parsing in GAS.
- Risks/study notes: This is syntax-only coverage; correctness depends on backend acceptance of control/space register operand forms.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/system2.s`
- Purpose: PA2.0-specific system-instruction coverage.
- Important symbols/configuration: `.LEVEL 2.0`; tests `rfi,r`, larger immediates in `ssm`/`rsm`, `mfctl,w`, and `probe`/`probei` with `,r` and `,w`.
- Dependencies/integration: Exercises PA2.0 parser branches and any widened/improved system-op encodings.
- Risks/study notes: Small file but useful for distinguishing 1.1 vs 2.0 acceptance rules.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/unit.s`
- Purpose: Unit instruction syntax coverage for PA-RISC 1.1.
- Important symbols/configuration: `.level 1.1`; covers `uxor`, `uaddcm`, `uaddcmt`, and `uaddcm,tc` with completers like `sbz/shz/sdc/sbc/shc/tr/nbz/nhz/ndc/nbc/nhc`.
- Dependencies/integration: Validates the HPPA assembler’s handling of unit-op completers and tri-register forms.
- Risks/study notes: Mostly parser coverage; good study target for understanding HPPA condition/result completer families outside the arithmetic core ops.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/unit2.s`
- Purpose: PA2.0 unit instruction coverage using `*` completer forms.
- Important symbols/configuration: `.LEVEL 2.0`; mirrors `unit.s` with `uxor,*...` and `uaddcm,*...`, including `uaddcm,tc,*...`.
- Dependencies/integration: Confirms PA2.0 acceptance of starred unit completers.
- Risks/study notes: Limited opcode variety, but it isolates syntax changes introduced by PA2.0.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/weird.s`
- Purpose: Stress test for STABS parsing, symbol naming, escaping, large constants, and odd metadata/data combinations.
- Important symbols/configuration: Heavy use of `.stabs`, `.export`, `.data`, `.align`, `.long`; defines many exported objects (`var0`, `primary`, `bad_neg0`, `array0`, `int256var`, `v_comb`, many `attr*`) and STABS entries containing punctuation-rich names, backslashes, malformed-looking or extreme constants, arrays, enums, pointers, and composite types.
- Dependencies/integration: Targets debug-string parsing, symbol table handling, and object/data emission rather than instruction encoding.
- Risks/study notes: Contains intentionally pathological strings and likely-invalid debug encodings; the main study value is escaping rules, delimiter handling, and resilience against unusual STABS payloads.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/align1.s`
- Purpose: Parser coverage for `.align` and related data allocation directives.
- Important symbols/configuration: Tests `.align 1`, `.align 8`, empty `.align`, `.align 4096`, plus uppercase `.ALIGN` and `.BLOCK` in `.data`.
- Dependencies/integration: Exercises HPPA-specific alignment semantics in both code and data sections, including the “default alignment if omitted” path noted in the comment.
- Risks/study notes: Important for section padding behavior; labels like `home_buff` and `current_buff` make layout-sensitive cases visible.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/align2.s`
- Purpose: Minimal alignment parse case.
- Important symbols/configuration: Only `.code` and `.align 3`.
- Dependencies/integration: Likely a small acceptance/rejection regression around non-power-of-two or unusual HPPA alignment values.
- Risks/study notes: No instruction follows, so the test is purely about directive parsing semantics.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/appbug.s`
- Purpose: Extremely small app-mode/input-scrubbing regression case.
- Important symbols/configuration: Contains only a preprocessor line marker `# 1 "crt0.s"`.
- Dependencies/integration: Targets GAS input preprocessing / “app” mode handling rather than HPPA code generation.
- Risks/study notes: Useful because failures here happen before normal assembly parsing.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/badfmpyadd.s`
- Purpose: Regression case around floating-point fused multiply/subtract syntax.
- Important symbols/configuration: Full procedure scaffold around `foobar`; key instruction is `fmpysub,sgl %fr5L,%fr7L,%fr5L,%fr22L,%fr4L`.
- Dependencies/integration: Uses `.EXPORT`, `.PROC`, `.CALLINFO`, `addil/ldo` relocation syntax, FP loads/stores, and `.comm` symbols `x`/`y`.
- Risks/study notes: The interesting part is the unusual FP operand/completer form; surrounding procedure boilerplate exists mainly to place it in realistic code.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/block1.s`
- Purpose: `.block` directive parsing coverage.
- Important symbols/configuration: Emits `.block` with no argument and `.block 0x3fffffff` under `.data`.
- Dependencies/integration: Tests how GAS interprets omitted size and very large size in HPPA syntax.
- Risks/study notes: Sparse file; likely paired with expected diagnostics or section-size checks elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/block2.s`
- Purpose: Negative/edge case for `.block`.
- Important symbols/configuration: Uses `.block -1`.
- Dependencies/integration: Parser/diagnostic test for invalid block sizes.
- Risks/study notes: No recovery content after the bad directive, so the file is likely meant to fail early.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/calldatabug.s`
- Purpose: Regression coverage for call argument layout, especially mixed integer/floating arguments and call descriptors.
- Important symbols/configuration: Defines `error__3AAAiidi`, `ok__3AAAidi`, and `main`; uses `.CALL ARGW...` metadata, frame setup, FP load/store (`fldds`, `fstds`), and a format string `"%d %lf %d\n"`.
- Dependencies/integration: Calls imported `printf` and `__main`; depends on HPPA calling convention directives and correct FP/integer argument placement.
- Risks/study notes: Good study target for how `.CALLINFO`, `.CALL`, and stack frame conventions interact with mixed GR/FR arguments.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/callinfobug.s`
- Purpose: Minimal parser regression for `.callinfo millicode`.
- Important symbols/configuration: Exports `divu,millicode`, enters `.proc`, then emits `.callinfo millicode`.
- Dependencies/integration: Exercises procedure metadata parsing without a real body.
- Risks/study notes: Useful for directive ordering/keyword acceptance rather than codegen.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/defbug.s`
- Purpose: Stress case for dense one-line directive/instruction parsing with `!` separators and labels.
- Important symbols/configuration: Packs `.export`, `.label`, `.proc`, `.callinfo`, `.entry`, branches, and instructions into a compressed stream; references imported `_seterrno`.
- Dependencies/integration: Targets the lexer/scrubber more than the backend encoder.
- Risks/study notes: High risk of tokenization bugs due to inline separators, comments, and label placement.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/entrybug.s`
- Purpose: Regression around `.ENTRY` with explicit entry-register metadata.
- Important symbols/configuration: `.PARAM foo,RTNVAL=GR`; `.CALLINFO FRAME=128,NO_CALLS,ENTRY_GR=1,ENTRY_FR=11`.
- Dependencies/integration: Tests procedure-header bookkeeping for entry GR/FR counts.
- Risks/study notes: Small but important for assembler-side ABI annotation parsing.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/exportbug.s`
- Purpose: Minimal `.EXPORT` parse case.
- Important symbols/configuration: Only `.EXPORT main,ENTRY,PRIV_LEV=3,RTNVAL=GR`.
- Dependencies/integration: Tests that export metadata can stand alone without a body in this input.
- Risks/study notes: Pure directive parsing; any failure is in keyword/value handling.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/exprbug.s`
- Purpose: Expression handling regression for label subtraction and section-relative data layout.
- Important symbols/configuration: Exports `icode` and `szicode`; uses `.word ic_argv1-icode`, `.word ic_path-icode`, `.blockz 4096`, and `szicode-icode`.
- Dependencies/integration: Exercises relocation reduction for same-section symbol differences and large zero-filled blocks.
- Risks/study notes: Good study file for how GAS resolves intra-section expressions without emitting relocations.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/fixup7bug.s`
- Purpose: Large generated HPPA assembly stressing fixups, relocations, control flow, and many C++ type-system helper routines.
- Important symbols/configuration: Defines a broad set of procedures including `alloc_type`, pointer/reference/function/member/array helpers, type lookup and checking functions, stub/method logic, fundamental-type initialization, and extensive debug-print helpers. It uses many reloc selectors (`L'`, `R'`, `$global$`), dynamic calls, obstacks, frame-heavy procedures, and literal strings.
- Dependencies/integration: Imports many external runtime/compiler/debugger symbols such as `xmalloc`, `memset`, `_obstack_newchunk`, `lookup_symbol`, `error`, `parse_and_eval_type`, `gdb_mangle_name`, `cplus_demangle`, `printf*_filtered`, `puts_filtered`, `complain`, `free`, and global type tables like `builtin_type_int`.
- Risks/study notes: This is the most integration-heavy file in the subset. It is valuable for studying HPPA ABI directives, relocation forms, stub generation, dynamic call thunks, and how large compiler-generated assembler stresses GAS fixup logic.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/global.s`
- Purpose: Regression for `$global$` expression parsing.
- Important symbols/configuration: Imports `foo,data`; key line is `addil L%foo-$global$,%r27`.
- Dependencies/integration: Specifically targets selector/expression handling around `sym-$global$`.
- Risks/study notes: Comment says “Official gas code will not accept sym-$global$,” so this file is documenting a known acceptance boundary or bug.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/labelbug.s`
- Purpose: Label parsing and whitespace scrubbing regression.
- Important symbols/configuration: Tests labels with and without colons, labels adjacent to instructions, and branch to `label_without_colon`.
- Dependencies/integration: Exercises front-end tokenization, not instruction semantics.
- Risks/study notes: The key hazard is loss of whitespace after a colonless label, especially when the operand begins with a non-numeric token.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/linesepbug.s`
- Purpose: Regression for `!` line separators interacting with directives.
- Important symbols/configuration: `foo:` followed by `.WORD 0 !.IMPORT $bar$,DATA`.
- Dependencies/integration: Tests whether the separator splits pseudo-ops correctly on one logical line.
- Risks/study notes: Tiny but parser-sensitive; failure mode is mis-tokenization of the second directive.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/lselbug.s`
- Purpose: Regression for `L%` selector parsing with parenthesized expressions.
- Important symbols/configuration: Compares `ldil/ldo L%(expr)` against unparenthesized `L%0x... | ...`.
- Dependencies/integration: Targets expression binding and selector application during immediate relocation encoding.
- Risks/study notes: Comment states older GAS generated garbage bits for the parenthesized form; this file isolates that case.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/nosubspace.s`
- Purpose: Procedure parsing in a manually selected `$TEXT$` space without explicit subspace setup.
- Important symbols/configuration: Starts with `.SPACE $TEXT$`; exports `mpn_add_n`; loop uses `ldws,ma`, `addc`, `addib,<>`, `stws,ma`, and returns carry in `%r28`.
- Dependencies/integration: Mixes space selection with a normal `.PROC/.CALLINFO/.ENTRY` function body.
- Risks/study notes: Useful for understanding section defaults and whether code emission works without `.SUBSPA $CODE$`.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/procbug.s`
- Purpose: Regression around `.proc`/`.entry`/`.exit` directive combinations.
- Important symbols/configuration: `divu` has `.proc` + `.callinfo` but no `.entry`; `divu2` adds `.entry` and `.exit`.
- Dependencies/integration: Tests procedure-state tracking in GAS.
- Risks/study notes: Good minimal case for assembler procedure lifecycle validation.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/regpopbug.s`
- Purpose: Register pseudo-op parsing and symbol arithmetic regression.
- Important symbols/configuration: Defines aliases with `.reg` (`r0`, `shift`, `fpreg10`, `shift2`) and an `.equ` expression `yabba: .equ r0 + shift`.
- Dependencies/integration: Exercises register-name symbols in expressions.
- Risks/study notes: Important because `.reg` symbols are not normal constants; assembler must preserve their semantics in `.equ`.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/space.s`
- Purpose: Miscellaneous spacing/whitespace tolerance regression for directives and operands.
- Important symbols/configuration: Contains millicode export, a standard procedure with spaced `.CALLINFO`, and `ble R%yabba(%sr4, %r0)` with irregular whitespace.
- Dependencies/integration: Tests parser robustness across directive arguments, case, and operand spacing.
- Risks/study notes: Not about semantics; it checks how forgiving the assembler is with layout.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/spacebug.s`
- Purpose: Expression-evaluated `.space` regression.
- Important symbols/configuration: Emits eight words at `start`, then `.space 0x20 - (. - start)`, then label `foo`.
- Dependencies/integration: Exercises current-location `.` arithmetic inside a reservation directive.
- Risks/study notes: Useful for verifying exact fill sizing and no off-by-one errors in location-counter math.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/ssbug.s`
- Purpose: `.SPACE`/`.SUBSPA` directive parsing coverage.
- Important symbols/configuration: Declares `$PRIVATE$`, `$TEXT$`, and subspaces `$DATA$`, `$BSS$`, `$SHORTBSS$`, `$LIT$`, `$CODE$` with flags like `QUAD`, `ALIGN`, `ACCESS`, `ZERO`, `SORT`, `CODE_ONLY`.
- Dependencies/integration: Directly targets HPPA SOM-style space/subspace metadata handling.
- Risks/study notes: No code/data payload; the whole value is in section-control directive acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/stdreg.s`
- Purpose: Standard register alias parsing (`%sp`, `%rp`, `%dp`, `%ret0`, `%arg0`, etc.).
- Important symbols/configuration: Simple function `foo` loads immediate `15` into standard aliases.
- Dependencies/integration: Tests alias mapping to underlying HPPA registers inside normal code.
- Risks/study notes: Good quick reference for accepted builtin register names.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/stringer.s`
- Purpose: String literal parsing regression.
- Important symbols/configuration: `.STRING "#include \"awk.def\"\x0a\x00"` and `.STRING "\0110x123"`.
- Dependencies/integration: Exercises embedded quote handling and octal escape termination.
- Risks/study notes: Comment notes past overconsumption of octal escapes; this file isolates escape-scanner correctness.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/undefbug.s`
- Purpose: Undefined symbol reference handling.
- Important symbols/configuration: `bl somewhere,%r2` with delay-slot `nop`.
- Dependencies/integration: Tests forward/undefined call symbol relocation emission.
- Risks/study notes: Minimal but important for undefined external symbol diagnostics/relocs.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/versionbug.s`
- Purpose: `.VERSION` directive parsing coverage.
- Important symbols/configuration: Only `.VERSION "abc123"`.
- Dependencies/integration: Tests metadata directive acceptance in code space.
- Risks/study notes: Pure parser case.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/xmpyubug.s`
- Purpose: Negative/acceptance boundary test for illegal format selectors on `xmpyu`.
- Important symbols/configuration: Tries `xmpyu,sgl`, `xmpyu,dbl`, `xmpyu,quad`.
- Dependencies/integration: Targets opcode-specific completer validation.
- Risks/study notes: Comment says `xmpyu` has no format selector, so this likely expects rejection diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/applybug.s`
- Purpose: Relocation-application regression using local label tables and self-relative offset patching.
- Important symbols/configuration: Data table `tab___2` of local labels, procedure `execute` that computes deltas from `L$0002`, writes halfwords into `optab`, then dispatches through offsets; `main` checks the produced string `"xyxyz"`.
- Dependencies/integration: Imports `$global$`, `$$dyncall`, `__main`, `strcmp`, `abort`, `exit`; uses `L'`/`R'` selectors, local label arithmetic, and `.comm` objects `optab`, `buf`, `p`.
- Risks/study notes: Strong relocation study case because correctness depends on label difference reduction and halfword stores of computed branch-table deltas.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug.s`
- Purpose: `ble` relocation regression with imported millicode symbol.
- Important symbols/configuration: Imports `$$dyncall,MILLICODE`; emits `ldil L%$$dyncall,%r2` then `ble R%$$dyncall(%sr4,%r2)`.
- Dependencies/integration: Tests paired `L%`/`R%` relocation handling for branch-and-link external calls.
- Risks/study notes: Small but central for call relocation encoding.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug2.s`
- Purpose: Absolute-address `ble` relocation case.
- Important symbols/configuration: Uses numeric target `0xc0001004` with `ldil L%...` and `ble R%...(%sr7,%r1)`.
- Dependencies/integration: Tests selector handling on raw constants instead of symbols.
- Risks/study notes: Useful contrast with symbol-based `blebug.s`.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug3.s`
- Purpose: Imported-symbol `ble` case using `%r0` base.
- Important symbols/configuration: `.import yabba,code`; `ble R%yabba(%sr4,%r0)`.
- Dependencies/integration: Exercises whether a direct `R%symbol` call form is accepted without a prior `ldil`.
- Risks/study notes: Tiny but relocation-form specific.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/exitbug.s`
- Purpose: Procedure termination regression.
- Important symbols/configuration: Exports `foo`, opens `.PROC`, emits `.CALLINFO FRAME=0`, then ends immediately with `.PROCEND`.
- Dependencies/integration: Tests whether a procedure can legally omit `.ENTRY`/`.EXIT`.
- Risks/study notes: Useful for state-machine edge cases in procedure handling.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/fixupbug.s`
- Purpose: Fixup handling across spaces/subspaces and a millicode target.
- Important symbols/configuration: Branches `b,n $$foo` before later defining `$$foo` under `.SPACE $TEXT$` / `.SUBSPA $MILLICODE$`.
- Dependencies/integration: Tests resolution of forward branch targets in a later subspace.
- Risks/study notes: Good minimal case for section-aware fixup resolution.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/funcrelocbug.s`
- Purpose: Complex functional relocation regression involving procedure labels, dynamic calls, runtime trampolines, and cache synchronization.
- Important symbols/configuration: Functions `g`, `f2___4`, `f`, `main`; literal trampoline `L$TRAMP0000`; uses `$$dyncall`, copies trampoline words into stack memory, flushes/invalidates caches with `fdc/fic/sync`, and calls through generated code.
- Dependencies/integration: Imports `abort`, `exit`, `__main`; depends on correct code/data relocation, function-label handling, stack-frame metadata, and executable trampoline generation.
- Risks/study notes: High-value study file for HPPA function descriptors, trampolines, and relocations that must survive self-modifying code setup.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/labelopbug.s`
- Purpose: Local-label operand relocation regression.
- Important symbols/configuration: Loads addresses of `L$0007` and `L$0002` with `ldil/ldo`, stores one on stack, compares against `%r29`, and branches through locals.
- Dependencies/integration: Exercises local-label symbol resolution in immediate operands and comparisons.
- Risks/study notes: Good small file for label-address materialization.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/longcall.s`
- Purpose: Long-distance branch/call relocation test.
- Important symbols/configuration: `foo` calls `bar`, then inserts `.blockz 262144` before return sequence; `bar` is a tiny callee.
- Dependencies/integration: Tests whether GAS/linker handle a call whose final displacement may exceed short-range assumptions.
- Risks/study notes: Distance, not semantics, is the point.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/picreloc.s`
- Purpose: PIC/data relocation emission case.
- Important symbols/configuration: Defines `bogo`, emits `.WORD bogo+4`, string data, `.EXPORT bogo`, and `.END`.
- Dependencies/integration: Tests self-referential data relocation in a data section.
- Risks/study notes: Minimal but useful for section-relative symbol-plus-constant handling.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/plabelbug.s`
- Purpose: Procedure-label (`P%`) relocation coverage.
- Important symbols/configuration: Data symbol `f` stores two `.word P%abort` entries; `main` calls `printf` after `__main`.
- Dependencies/integration: Imports `abort`, `printf`, `__main`; tests emission of procedure label relocations into data.
- Risks/study notes: Important on HPPA where function pointers/procedure labels can differ from raw code addresses.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/r_no_reloc.s`
- Purpose: Case where some expressions should not leave relocations in the final object.
- Important symbols/configuration: Large data object `s`, simple function `g`, and data symbol `l` containing `.WORD P'g`; includes copyright/version metadata.
- Dependencies/integration: Uses procedure-label syntax with a quoted selector form and exports both data and entry symbols.
- Risks/study notes: The filename suggests checking relocation suppression/reduction rather than just parsing.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce.s`
- Purpose: Relocation reduction around a stored procedure label and direct call.
- Important symbols/configuration: Defines `foo` with `ARGW0=FR`; literal `LC$0000` contains `.word P%foo`; `bar` loads that word then directly `bl foo,%r2`.
- Dependencies/integration: Tests whether seemingly redundant or reducible function relocations are simplified correctly.
- Risks/study notes: Useful for contrasting procedure-label data with direct call relocations in one file.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce2.s`
- Purpose: Relocation reduction for text literals and FP constants under explicit spaces/subspaces.
- Important symbols/configuration: Defines literals `L$P0000`, `L$C0000`, `L$C0001`; function `g` uses `T'...` addressing to load a double into `%fr4`; `main` compares returned FP value and aborts on mismatch.
- Dependencies/integration: Imports `$global$`, `$$dyncall`, `abort`, `exit`; exercises `T'` relocations, FP loads, and section switching between `$LIT$` and `$CODE$`.
- Risks/study notes: Strong study case for literal-pool addressing and relocation reduction in mixed text/literal spaces.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce3.s`
- Purpose: Simple global-data relocation reduction case.
- Important symbols/configuration: Data objects `blah`, `foo`, `yabba`; function `bar` materializes `yabba-$global$` and stores `2` into it.
- Dependencies/integration: Exercises `L'`/`R'` global-data addressing against a normal exported variable.
- Risks/study notes: Good minimal example of standard global-address materialization.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/roundmode.s`
- Purpose: Selector/rounding-mode relocation regression.
- Important symbols/configuration: Alternates `LR'foo-0x12345` with `RR'foo-0x12345`, then plain `L'`/`R'` forms.
- Dependencies/integration: Tests relocation-mode switching and comment-noted optimization of useless rounding-mode relocations.
- Risks/study notes: Important if the assembler canonicalizes equivalent selector pairs incorrectly.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/selectorbug.s`
- Purpose: Selector parsing coverage inside data and procedure metadata contexts.
- Important symbols/configuration: Data symbol `intVec_error_handler` stores `.word P%default_intVec_error_handler__FPCc`; code symbol `foo` is a small exported procedure with `.stabd`.
- Dependencies/integration: Combines procedure-label relocation with debug directive emission.
- Risks/study notes: Small cross-feature test: relocation selectors must coexist with stabs and proc directives.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/align3.s`
- Purpose: Mixed space/subspace and alignment behavior around an intervening `.blockz` and a procedure.
- Important symbols/configuration: Declares `$PRIVATE$/$DATA$` and `$TEXT$/$CODE$`, emits `.blockz 4`, then inside `main:` re-enters spaces/subspaces before a small procedure.
- Dependencies/integration: Tests whether repeated space/subspace directives around labels/procedures preserve correct section state.
- Risks/study notes: Interesting because section directives appear both before and after `main:`.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/align4.s`
- Purpose: Alignment under unusual subspace naming.
- Important symbols/configuration: `.space $TEXT$`, `.subspa $YABBA$`, `.subspa $MILLICODE$`, `.align 64`.
- Dependencies/integration: Exercises subspace switching followed by a large alignment.
- Risks/study notes: No payload is emitted, so any failure is in section/subspace bookkeeping or alignment acceptance.
