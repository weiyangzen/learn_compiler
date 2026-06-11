## `sources/binutils-gdb/gas/testsuite/gas/cris/binop.s`
Purpose: template-driven exhaustive CRIS binary-op coverage via `@OC@` substitution across `.b/.w/.d`, register/memory/immediate forms, indexed modes, autoincrement, ternary forms, and destination-memory variants. Key symbols are range/offset constants (`const_int_32`, `three2767`, `externalsym`, `notstart`); it depends on the CRIS parser, expression folding, and relocation handling. Risk/study: comments explicitly note missing 16/32-bit offset cases, so coverage is broad but intentionally not complete.

## `sources/binutils-gdb/gas/testsuite/gas/cris/bork.s`
Purpose: host/C-library-sensitive lexer test proving ISO-8859-1 bytes inside comments do not terminate the line early. It has no behavioral symbols beyond `start` and a single `nop`; integration is purely parser robustness. Risk: expected behavior can vary with host locale/libc handling.

## `sources/binutils-gdb/gas/testsuite/gas/cris/bound-err-1.s`
Purpose: negative test for CRIS `bound` memory operands under `--march=v32`. `dg-options "--march=v32"` and three `dg-error "operands"` annotations define the contract: memory forms like `[r3]` must be rejected on v32. Study note: this is arch-gating, not general syntax validation.

## `sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-1.s`
Purpose: warning test that an external-branch target forces 32-bit branch expansion with `-N`. Important config is `dg-options "-N"` and the `ba external_symbol` line annotated with `dg-warning`. Integration role: verifies assembler diagnostics for relaxed branch growth, not just emitted code.

## `sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-2.s`
Purpose: same warning path as above, but with a long forward in-section target created by `.space 32768,0`. Key symbol is `long_forward`; the warning confirms size-based relaxation, not unresolved-symbol handling. Risk/study: threshold behavior is distance-sensitive.

## `sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-3.s`
Purpose: backward-branch warning coverage for branch expansion under `-N`. The `.space 32768,0` forces `ba start` out of short range, exercising reverse-distance relaxation and warning emission. Integration role: complements forward/external cases.

## `sources/binutils-gdb/gas/testsuite/gas/cris/branch.s`
Purpose: large CRIS branch relaxation matrix covering 8/16/32-bit encodings, forward/backward targets, and many condition mnemonics. Labels `startm32`, `startm16`, `start`..`start10`, `endp16`, `endp32` plus carefully tuned `.space` expressions create boundary distances. Study note: this is core relaxer coverage; the arithmetic comments document exact size assumptions, so any encoding-size change can invalidate the layout.

## `sources/binutils-gdb/gas/testsuite/gas/cris/break.s`
Purpose: range and alias coverage for `break`, including symbolic immediate `breakpoint` and all literals `0..15`. `breakpoint` is defined after use with `.set breakpoint,2`, so the file also checks late constant resolution. Risk: only legal range is tested here; errors live elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/cris/brokw-1.s`
Purpose: “broken-word” test for a single `.word sym1 - sym2` that should trigger secondary jump-table handling when the destination is far away. Symbols `sym1`, `sym2`, `next_label` and the comment describe the expected inserted branch/jump scaffold. Integration role: exercises assembler rewriting of word-sized switch-table offsets.

## `sources/binutils-gdb/gas/testsuite/gas/cris/brokw-2.s`
Purpose: same mechanism as `brokw-1.s`, but with two `.word` entries so ordering of synthesized secondary jump-table jumps matters. Symbols `sym1`, `sym3`, and `sym2` model a two-case switch table. Study note: good for verifying stable emission order of jump-table thunks.

## `sources/binutils-gdb/gas/testsuite/gas/cris/brokw-3.s`
Purpose: stress test for broken-word handling when the primary table has more entries than fit under a single short branch to the secondary table. It builds a rudimentary switch dispatch (`subs.b`, `bound.b`, `adds.w [pc+r0.w],pc`) and 43 `.word` offsets. Risk/study: comments note disassembler confusion around the table; the file is also a basic case-recognition test.

## `sources/binutils-gdb/gas/testsuite/gas/cris/brokw-3b.s`
Purpose: CRISv32 variant of the previous switch-table/broken-word test, using `lapc`, `acr`, and `jump acr` instead of PC-relative `adds.w`. The `.word symN - .` pattern makes offsets self-relative at each entry. Integration role: validates v32-specific switch lowering and secondary-branch generation.

## `sources/binutils-gdb/gas/testsuite/gas/cris/bwtest-err-1.s`
Purpose: negative broken-word overflow case where the secondary jump table itself becomes unreachable. The `funct` routine uses a primary jump table at `pjt`; `.space 32760,0xFF` pushes `far1/far2` too far, and the line is annotated for four overflow errors. Study note: comments explain line-number imprecision as a known BW diagnostics limitation.

## `sources/binutils-gdb/gas/testsuite/gas/cris/ccr.s`
Purpose: flag-manipulation syntax coverage for `setf`/`clearf`, including old names, empty lists, single flags, mixed-order groups, and newer ETRAX names (`m`, `b`). `ax`, `ei`, `di` are included as related flag-state instructions. Integration role: verifies mnemonic aliases and flag-list parsing, not flag semantics.

## `sources/binutils-gdb/gas/testsuite/gas/cris/continue.s`
Purpose: line-continuation parser test using `@` to continue onto the next instruction while keeping a commented-out line inert. The live line `move.d r7,[r8]@ move.d r9,[r8]` must split, while the preceding commented line must not. Risk: purely lexical; no target-encoding depth here.

## `sources/binutils-gdb/gas/testsuite/gas/cris/diffexp-ovwr.s`
Purpose: regression test for non-immediate difference expressions in `.byte` and quick operands. Symbols `a` and `b` feed expressions like `0xf0+b-a-0xc7`; the file checks byte writes do not overrun and quick-operand evaluators accept difference expressions. Integration role: expression sizing and storage correctness.

## `sources/binutils-gdb/gas/testsuite/gas/cris/fragtest.s`
Purpose: frag/relaxation test for CRIS branches at multiple exact distances, including circular cases that depend on branch size decisions. Labels `l1`..`l12` plus comments record expected encoded sizes and displacements. Study note: this is assembler-internal frag accounting coverage, so layout arithmetic is the point.

## `sources/binutils-gdb/gas/testsuite/gas/cris/labfloat.s`
Purpose: parser disambiguation test proving labels like `0f`/`0b` are treated as local labels, not floating constants. `move.d 0f,r4` and `cmp.d 0b,r4` are the minimal reproducer. Integration role: lexer/parser correctness around numeric-label syntax.

## `sources/binutils-gdb/gas/testsuite/gas/cris/macroat.s`
Purpose: macro-local label test showing `\@` performs macro-unique token replacement and does not split lines. Macro `test_h_gr` emits `beq test_gr\@` and a matching label. Study note: important for hygienic macro expansion in target assembly.

## `sources/binutils-gdb/gas/testsuite/gas/cris/march-err-1.s`
Purpose: front-end option validation for an unsupported `--march=whatever`. The whole file is just a harness for the top-level `dg-error` on option parsing. Integration role: CLI diagnostics rather than assembly semantics.

## `sources/binutils-gdb/gas/testsuite/gas/cris/march-err-2.s`
Purpose: same as above, but with `--march=v10_v32`, which is a tempting substring mashup of valid names. It ensures exact option matching rather than prefix/substring acceptance. Study note: guards against sloppy architecture-name parsing.

## `sources/binutils-gdb/gas/testsuite/gas/cris/mulbug-err-1.s`
Purpose: alignment-warning/error coverage for multiply instructions at hardware-bug-prone locations under `--emulation=criself`. Multiple executable sections with different `.p2align`/`.p2alignw` patterns place `muls`/`mulu` at safe and unsafe offsets. Integration role: target-specific hazard detection coupled to section alignment and instruction position.

## `sources/binutils-gdb/gas/testsuite/gas/cris/nosep.s`
Purpose: parser test that `;` is not treated as an instruction separator in CRIS syntax. `moveq 0,r2;nop` should stay one malformed line, followed by `di`. Study note: complements positive separator tests elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/cris/operand-err-1.s`
Purpose: broad negative-operand matrix for invalid CRIS forms, including wrong arity, illegal memory destinations, odd addressing modes, and deliberately obscure unrecognized-but-architecturally-real cases. Symbols `whatever`/`external_symbol` and many malformed bracket expressions target parser and semantic validation. Risk/study: comments explicitly distinguish “architecturally possible” from “assembler-supported.”

## `sources/binutils-gdb/gas/testsuite/gas/cris/pic-err-1.s`
Purpose: negative PIC relocation-size checking under `--pic --no-underscore --emulation=criself`. It mixes `GOTPLT16`, `GOTPLT`, `GOT`, and `GOT16` suffixes with byte/word/dword/register-special destinations to ensure size mismatches error. Study note: some byte-size checks are marked `xfail`, documenting known validation gaps.

## `sources/binutils-gdb/gas/testsuite/gas/cris/pic-err-2.s`
Purpose: option-combination rejection for `--pic` with a.out emulation (`crisaout`). It is a CLI/configuration negative test, not instruction coverage. Integration role: format-specific feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/cris/pic-err-3.s`
Purpose: same `--pic` rejection, but when a.out is the default target rather than explicitly selected. This catches default-format paths in option validation. Study note: useful for host/target default combinations.

## `sources/binutils-gdb/gas/testsuite/gas/cris/prefix.s`
Purpose: exhaustive CRIS prefix-instruction coverage for `bdap`, sized `bdap.{b,w,d}`, register/memory-indexed forms, `biap`, and `dip`, with many literal ranges and external symbols. It pairs each prefix with a following load/store to force prefix attachment. Risk/study: heavy on encoding/range boundary coverage; external symbols test relocation-capable prefix operands too.

## `sources/binutils-gdb/gas/testsuite/gas/cris/push-err-1.s`
Purpose: v32 negative test that `push`/`pop` synonyms do not exist under `--march=v32`. Four lines with GPR and special-register operands are all annotated `dg-error "Unknown"`. Integration role: architecture-specific mnemonic availability.

## `sources/binutils-gdb/gas/testsuite/gas/cris/push-err-2.s`
Purpose: same negative test for the `common_v10_v32` compatibility subset, where legacy push/pop macros must also stay disabled. This ensures subset mode does not silently re-enable pre-v32 conveniences. Study note: arch-subset behavior matters as much as pure-v32 here.

## `sources/binutils-gdb/gas/testsuite/gas/cris/pushpop.s`
Purpose: positive/negative coverage of CRIS push/pop built-in macros and near-miss stack-address forms that must not be canonicalized as pushes/pops. It uses many `[sp=sp±N]` loads/stores around actual `push`/`pop` calls. Risk/study: assembler pattern-recognition must be precise; comments document intended non-matches.

## `sources/binutils-gdb/gas/testsuite/gas/cris/pushpopv32.s`
Purpose: proves that raw stack-manipulation sequences on v32 are assembled as ordinary instructions, not rewritten as `push`/`pop` macros. Uses `subq`, `move.d [sp+]`, and `move [sp+],srp`. Integration role: complements the explicit v32 error tests with accepted canonical forms.

## `sources/binutils-gdb/gas/testsuite/gas/cris/quick.s`
Purpose: template for quick-immediate operand classes via `@OC@`, covering unsigned 5-bit, unsigned 6-bit, and signed 6-bit expression folding. Constants `twenty2`/`mtwenty2` are chosen so symbolic arithmetic lands exactly on boundaries. Study note: good reference for which immediates are expected to encode as “quick” forms.

## `sources/binutils-gdb/gas/testsuite/gas/cris/range-err-1.s`
Purpose: comprehensive negative range test for CRIS immediates across `moveq`, `addq/subq`, `break`, `movs/movu`, and sized arithmetic. It uses symbolic large constants (`two701867`, `const_int_m32`, `three2767`) so both literal parsing and expression evaluation feed the range checker. Risk/study: multiple `xfail` annotations document historical inconsistencies on sign/width handling.

## `sources/binutils-gdb/gas/testsuite/gas/cris/range-err-2.s`
Purpose: semantic error test showing symbol-valued immediates are invalid where small constants are required (`moveq`, `addq`, `break`). `external_symbol` is intentionally unresolved. Integration role: distinguishes “out of range” from “not constant.”

## `sources/binutils-gdb/gas/testsuite/gas/cris/range-err-3.s`
Purpose: additional range checks for v32-style/special operands: `asrq`, moves to `$p0/$p5`, and `bdap.b` with an oversized immediate. It targets messages containing “Immediate value not in ... range.” Study note: complements main CRIS range suite with non-GPR destinations.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bcnst.s`
Purpose: read/disassembly fixture for branch-to-constant forms (`bmi` to absolute-looking expressions). There is no harness annotation, so the file mainly feeds dump-based output comparison. Risk: semantics depend on how CRIS treats bare constants as branch targets.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bcnst2.s`
Purpose: parser/disassembly corner case with `bmi x0x42`, where the operand looks partly numeric but is a symbol token. `nop` keeps layout simple for dump comparison. Study note: this isolates tokenization behavior.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bkw4.s`
Purpose: large broken-word/readback fixture with many `.word .Lxxxx-.` entries, two distant landing labels, and a `jsr y`. It stresses secondary jump-table generation and disassembly stability in a realistic dense table. Integration role: dump-based verification of repaired word offsets.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bkw5.s`
Purpose: macro-generated scale test for thousands of `.word` case entries, optional `extra`, and forced secondary jump-table creation after `.fill 32768`. Macros `case`, `case_label`, and `padder` build the table and labels deterministically. Risk/study: this is a stress harness for table size, macro expansion, and broken-word fixups.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bound1.s`
Purpose: positive operand/readback coverage for `bound.{b,w,d}` with register and immediate sources only. It intentionally excludes memory operands, complementing the v32 error test. Integration role: baseline accepted encodings.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-dtpoffd1.s`
Purpose: relocation fixture for `.dtpoffd` in a TLS section plus text use sites. Symbols `x` in `.tdata` and external `extsym` are referenced with offsets. Study note: verifies assembler acceptance of local and external DTP-relative data emission.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-pcplus.s`
Purpose: readback coverage for CRIS `$pc=` addressing forms with register-scaled and immediate components. It mixes special-register destinations (`$srp`, `$p0`, `$p1`) and GPR destinations. Integration role: parser/encoder support for explicit PC-update operands.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-pcrel1.s`
Purpose: PC-relative expression evaluation test using `.` and label arithmetic in both immediate and memory forms. Labels `x/xx/y/yy/z` and inner labels `y00` etc. create forward/backward/self-relative variants. Risk/study: good study file for how GAS normalizes `.+N` and `label-(other-const)` on CRIS.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-pcrel2.s`
Purpose: relaxation border-case matrix for CRIS PC-relative memory operands at 8/16/32-bit thresholds and across same/other sections. Labels `x1..x8`, `z`, and section `.text.other` create exact signed-boundary cases. Integration role: validates relaxer decisions around `127/128` and `32767/32768`.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-pic-1.s`
Purpose: positive PIC relocation fixture covering `GOTOFF`, `GOT`, `GOTPLT`, `PLT`, `PLTG`, `GOT16`, and `GOTPLT16` in normal and odd-but-accepted contexts. It mixes memory, immediate, three-operand arithmetic, and indexed destination-address forms. Study note: comments admit some operands are semantically questionable but intentionally GAS-valid.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-pic-2.s`
Purpose: regression test that `movs.w symbol:GOT16`/`GOTPLT16` with large symbol distances does not cause premature assembler rejection. `.space 65536,0` forces a large offset. Integration role: relocations should carry size semantics without front-end range rejection.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-regprefix-1.s`
Purpose: mixed-mode register-prefix readback test toggling `.syntax no_register_prefix` and `.syntax register_prefix`. It deliberately includes ambiguous tokens (`r5`, `r10`, `ibr`, `srp`, `r16`) to show how the parser reinterprets them under each mode. Study note: useful map of prefix-driven ambiguity resolution.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-spr-1.s`
Purpose: readback coverage for CRIS special registers `s0..s15` in both read and write directions. Two labeled blocks `a` and `b` keep directionality separated. Integration role: validates mnemonic aliases and operand-class recognition for SPRs.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-tls-1.s`
Purpose: positive non-PIC TLS relocation fixture covering `GD`, `TPOFF`, `TPOFF16`, and `IE`. It uses local TLS symbol `x` plus externals in immediate, indexed, and three-operand forms. Study note: some forms are “questionable PIC semantics” but intentionally accepted by GAS.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-tls-2.s`
Purpose: positive PIC TLS relocation coverage for `TPOFFGOT`, `TPOFFGOT16`, `GDGOTREL`, `GDGOTREL16`, `DTPREL`, and `DTPREL16`. It mirrors the PIC style of `rd-pic-1.s` with indexed memory and odd valid combinations. Integration role: relocation suffix parsing and operand-class acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v10_32o-2.s`
Purpose: branch-size boundary dump fixture for `ba` and `beq` in the combined v10/v32 mode. Carefully chosen `.space` values create near-32767 and near-127*2 limits for forward/backward branches. Study note: intended for output comparison, not diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-b1.s`
Purpose: v32 unconditional branch range/readback coverage with exact near-boundary spacing. Repeated `ba` pairs test identical targets in different range contexts. Integration role: confirms v32 encoder/relaxer behavior for `ba`.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-b2.s`
Purpose: v32 conditional/call-branch variant of the above, covering aliases like `bhs/bhi/bcs/blo/bls/bsb`. Distances are tuned exactly as in `rd-v32-b1.s`. Study note: includes `bsb`, so this also covers branch-to-subroutine encoding.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-b3.s`
Purpose: cross-section branch readback test on v32. Labels `a` and `b` live in different `.text` sections, with delay-slot-like neighboring instructions. Integration role: validates relocation/disassembly for inter-section local branches.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-f1.s`
Purpose: v32 flag-name acceptance test for lowercase/uppercase `c,v,z,n,x,i,u,p`. It is the positive companion to v32 flag error tests. Study note: case-insensitive parsing is part of the contract here.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-i1.s`
Purpose: v32 `addc` operand coverage with immediates, `acr`, external expressions, zero, and `[pc+]` literal-pool form. The `.dword 20021991` provides the literal loaded through `[pc+]`. Integration role: positive syntax/encoding coverage for a v32-only instruction.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-l1.s`
Purpose: positive `lapc`/`lapc.d` coverage with literal and symbol operands. Labels are minimal (`a`) because the point is operand acceptance and emitted form. Study note: distinguishes sized and unsized `lapc`.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-l3.s`
Purpose: explicit `.arch v32` coverage for `lapcq` and `bsr`, with a nearby target `y` to keep `lapcq` in range. Integration role: positive test for short-form PC load. Risk: range tightness matters if instruction sizes change.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-l4.s`
Purpose: more detailed `lapcq`, `lapc`, and `lapc.d` distance/readback matrix around labels `a/x/xx/xxx` and `a0/a1` families. The inserted `nop`s and `.space 28,0` shape exact target spacing. Study note: good reference for short-vs-long PC-load thresholds.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32s-2.s`
Purpose: positive test that v32 byte/word-sized special registers (`vr`, `pid`, `srs`, `wz`, `exs`, `eda`) accept 32-bit immediates or symbol operands. This explicitly distinguishes v32 behavior from pre-v32 CRIS. Integration role: operand-width semantics for special-register moves.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32s-3.s`
Purpose: readback check for moving GPRs into the same v32 special registers. It is purely disassembly/alias coverage. Study note: complements immediate forms in `rd-v32s-2.s`.

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32s-4.s`
Purpose: exhaustive `p0..p15` special-register alias coverage in all directions: GPR<->pN, immediate->pN, pN->memory, and memory->pN. Integration role: validates alias mapping for the numbered special-register namespace. Risk/study: broad syntactic surface, little semantic checking.

## `sources/binutils-gdb/gas/testsuite/gas/cris/regprefix-err-1.s`
Purpose: negative test for `.syntax register_prefix`, ensuring missing `$` prefixes fail and some unambiguous symbol interpretations still work. It intentionally contrasts behavior before and after switching to `.syntax no_register_prefix`. Study note: comments call out one ambiguity (`[$r12+r10]`) as a deliberate strictness choice.

## `sources/binutils-gdb/gas/testsuite/gas/cris/regreg.s`
Purpose: template for register-to-register opcodes via `@OC@`, reused for fixed-size and sized instructions. It covers a small but representative spread of source/destination registers including `r0` and `r13`. Integration role: basic operand-class smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/cris/return.s`
Purpose: positive coverage for `ret`, `reti`, and `retb`, each followed by `nop`. The comments note the `nop`s are there in case warnings are later added. Study note: intentionally simple return-instruction baseline.

## `sources/binutils-gdb/gas/testsuite/gas/cris/scc.s`
Purpose: coverage of CRIS set-on-condition mnemonics and aliases (`scc/shs`, `scs/slo`, etc.), including `sext` and `swf`. Integration role: parser alias mapping for condition-code-setting instructions. Study note: comments distinguish where newer names should be added.

## `sources/binutils-gdb/gas/testsuite/gas/cris/sep-err-1.s`
Purpose: negative separator test where `nop|moveq 0,r10` should be parsed as an unknown opcode, not two instructions. Integration role: CRIS line-splitting rules. Risk: complements `nosep.s` and `separator.s`.

## `sources/binutils-gdb/gas/testsuite/gas/cris/sep-err-2.s`
Purpose: negative separator test where `|` after a valid instruction body corrupts operands rather than starting a second opcode. The expected diagnostic is operand-related. Study note: exercises a different parse path than `sep-err-1.s`.

## `sources/binutils-gdb/gas/testsuite/gas/cris/sep-err-3.s`
Purpose: negative separator/comment interaction test where `#` after an instruction is not a valid separator here and should break operand parsing. Integration role: distinguishes CRIS syntax from assemblers where `#` starts comments or instruction splits.

## `sources/binutils-gdb/gas/testsuite/gas/cris/separator.s`
Purpose: positive/neutral separator behavior sample showing what `;` and `#` do in live, commented, and `previous`-style contexts. The file “should only have nops,” so it mostly serves dump-based parser verification. Study note: comments explicitly document unresolved design choices in separator syntax.

## `sources/binutils-gdb/gas/testsuite/gas/cris/shexpr-1.s`
Purpose: regression for a shifted/compound expression that previously lost a bit. The whole payload is one `move.d ((0x17<<23)+((0xfede4194/8192)<<4)+8),r6`. Integration role: arithmetic-expression folding correctness.

## `sources/binutils-gdb/gas/testsuite/gas/cris/string-1.s`
Purpose: string-literal escape parsing test, especially `\0x20`, octal `\040`, `\x20`, quotes, and newline escapes. Two `.ascii` directives provide concatenation and mixed escapes. Risk/study: comment notes historical ambiguity around `"\x20a"` tokenization.

## `sources/binutils-gdb/gas/testsuite/gas/cris/string-2.s`
Purpose: variant of the previous string test with slightly different raw/escaped spacing in the first literal. Integration role: ensures subtle escape parsing changes still preserve expected byte output. Study note: effectively a paired regression corpus.

## `sources/binutils-gdb/gas/testsuite/gas/cris/tls-err-1.s`
Purpose: non-PIC TLS relocation size-mismatch negative matrix for `TPOFF16`, `TPOFF`, `GD`, and `IE`. It mirrors `pic-err-1.s` structure but for TLS suffixes. Risk: some byte-sized cases are marked `xfail`, documenting incomplete validation.

## `sources/binutils-gdb/gas/testsuite/gas/cris/tls-err-2.s`
Purpose: PIC TLS relocation size-mismatch negatives for `GDGOTREL16`, `GDGOTREL`, `TPOFFGOT16`, `TPOFFGOT`, `DTPREL`, and `DTPREL16` under `--pic`. Integration role: suffix-width enforcement in PIC TLS mode.

## `sources/binutils-gdb/gas/testsuite/gas/cris/tls-err-3.s`
Purpose: mode-mismatch test ensuring PIC-only TLS suffixes are rejected in non-PIC assembly. `GDGOTREL`, `DTPREL`, and `TPOFFGOT` are all expected to trigger operand errors. Study note: complements size checks with mode checks.

## `sources/binutils-gdb/gas/testsuite/gas/cris/unimplemented.s`
Purpose: acceptance test for CRIS mnemonics that are architecturally reserved/unimplemented but still present in opcode tables (`bmod`, `bstore`, `div`). It exercises several addressing forms and register combinations. Integration role: ensures table entries remain non-duplicated and parseable.

## `sources/binutils-gdb/gas/testsuite/gas/cris/unop.s`
Purpose: unary-op template matching `binop.s` in breadth, using `@OC@` across registers, memory, indexed modes, long immediates, computed addresses, and indirect memory. Symbols/constants mirror `binop.s` (`const_int_32`, `two701867`, `externalsym`, `notstart`). Risk/study: comments again note intentionally missing offset classes.

## `sources/binutils-gdb/gas/testsuite/gas/cris/us-err-1.s`
Purpose: option incompatibility test for `--no-underscore` with a.out emulation. It is a pure top-level diagnostic harness. Integration role: command-line validation.

## `sources/binutils-gdb/gas/testsuite/gas/cris/us-err-2.s`
Purpose: directive/option mismatch test where `.syntax no_leading_underscore` requires `--no-underscore` but the file is assembled with `--underscore`. Study note: verifies assembler state derives from both CLI and in-source directives.

## `sources/binutils-gdb/gas/testsuite/gas/cris/us-err-3.s`
Purpose: opposite mismatch: `.syntax leading_underscore` under `--no-underscore --emulation=criself` must error. Integration role: symmetric validation of underscore-mode directives.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-1.s`
Purpose: large negative suite proving v32-only mnemonics/operands are not accepted under `--march=v0_v10`. It covers `acr`, `addc`, `addo`, `lapc`, `addoq`, `bas*`, `bsb/bsr`, `fidx*`, `jas*`, `mcp`, v32 special registers, `rfe/rfg/rete/retn`, `ssb`, `sfe`, `halt`, and `rfn`. Study note: some lines intentionally parse symbols like `$acr`/`$srp` as ordinary symbols, showing the difference between parser acceptance and actual v32 operand recognition.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-10.s`
Purpose: explicit range-check negatives for `addo.b` and `addo.w` under `--march=v32`. It places valid edge values beside invalid ones to pin the signed 8-bit and 16-bit boundaries. Integration role: dedicated v32 immediate-range diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-11.s`
Purpose: same idea for `addoq`, where valid range is signed 8-bit. The comments explain why only explicit constant checking is covered here. Study note: separate because `addoq` range checking occurs later in the pipeline.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-2.s`
Purpose: compatibility-mode negative test showing broken `.word` offset handling is unimplemented in `common_v10_v32`. It reuses the classic `sym1 - sym2` far-table pattern but expects a front-end error rather than a crash. Integration role: graceful failure path.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-3.s`
Purpose: v32 flag-set negative test: pre-v32-only flags `d`/`m` must be rejected under `--march=v32`. It is small but precise flag-namespace gating. Study note: complements positive `rd-v32-f1.s`.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-4.s`
Purpose: inverse flag gating: v32-only flags `p`/`u` are rejected under `--march=v0_v10`, while legacy/common flags remain accepted. Integration role: architecture-specific `setf/clearf` validation.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-5.s`
Purpose: common-subset flag filtering under `--march=common_v10_v32`, rejecting both v32-only and pre-v10-only flags while keeping common ones (`z`, `X`, `c`, `V`, `n`, `i`). Study note: tests the intersection semantics, not either full ISA.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-6.s`
Purpose: v10-mode flag validation where `p/u/d/e` are illegal but older `b/m` remain allowed. Integration role: finer-grained architectural history encoded in the flag parser.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-7.s`
Purpose: `lapcq` out-of-range negative test under `--march=v32 --emulation=criself`. `a` and `x` are separated by `.space 30`, forcing both self and forward references beyond the 4-bit unsigned form. Study note: very tight range-specific diagnostic harness.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-8.s`
Purpose: compatibility-mode operand rejection for `$usp`, which has incompatible register numbering between v10 and v32. Moves to/from `$usp` and immediate-to-`$usp` must fail in `common_v10_v32`. Integration role: protects ambiguous special-register aliases.

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-9.s`
Purpose: negative test showing `test.{b,w,d} R` register-only forms do not exist on v32. Three lines target GPR and `acr` operands. Study note: small but important opcode-form exclusion.

## `sources/binutils-gdb/gas/testsuite/gas/crx/arith_insn.s`
Purpose: broad positive CRX arithmetic corpus over byte/word/dword opcodes (`add*`, `sub*`, `and*`, `or*`, `xor*`, `mul*`, `mov*`, `cmp*`) with immediate and register operands. Each label doubles as a symbolized entry point for dump comparison. Integration role: encoder/disassembler baseline for CRX scalar arithmetic, including signed/unsigned immediate parsing.

## `sources/binutils-gdb/gas/testsuite/gas/crx/beq_insn.s`
Purpose: CRX zero-compare branch instruction coverage (`beq0*`/`bne0*`) across byte/word/dword forms. The `*+N` targets use decimal, hex, and octal syntax, so immediate parsing is part of the test. Study note: compact branch-operand coverage.

## `sources/binutils-gdb/gas/testsuite/gas/crx/bit_insn.s`
Purpose: positive coverage for CRX bit operations `cbit*`, `sbit*`, and `tbit*` over byte/word/dword sizes. It mixes absolute addresses, based offsets, postindexed forms, scaled indexed addressing, and register-target dword cases. Integration role: address-mode coverage is as important here as opcode coverage.

## `sources/binutils-gdb/gas/testsuite/gas/crx/br_insn.s`
Purpose: CRX branch/jump corpus spanning conditional branches, decrement-and-branch forms, and branch/jump-and-link instructions (`bal`, `jal`, `jalid`). Offsets are varied widely, including large positive/negative values, to exercise range encoding and relocation paths. Study note: labels by mnemonic simplify dump diffs.

## `sources/binutils-gdb/gas/testsuite/gas/crx/cmov_insn.s`
Purpose: positive CRX conditional-move coverage for all documented condition variants (`cmoveqd`, `cmovned`, etc.). Every body is a single register-register instruction, isolating opcode decoding. Integration role: opcode table completeness.

## `sources/binutils-gdb/gas/testsuite/gas/crx/cmpbr_insn.s`
Purpose: large CRX compare-and-branch matrix across byte/word/dword sizes and many signed/unsigned conditions. It deliberately mixes register-vs-register and small-immediate compare operands, plus large branch displacements. Study note: especially valuable for checking immediate-width and displacement encoding together.

## `sources/binutils-gdb/gas/testsuite/gas/crx/cop_insn.s`
Purpose: positive coverage for CRX coprocessor/control-transfer instructions (`cpi`, `mtcr/mfcr`, `mtcsr/mfcsr`, load/store CR lists, `bcop`, `cpdop`, `mtpr/mfpr`, `cinv`). Register-list syntaxes and coprocessor selector immediates are central symbols. Integration role: parser support for specialized operand grammars.

## `sources/binutils-gdb/gas/testsuite/gas/crx/gas-segfault.s`
Purpose: regression for PR 1063 where a very long mangled symbol name used to crash GAS. The file defines a huge function name, calls it from `_main`, and uses normal ELF metadata. Study note: crash-proofing/strtab handling is the point, not opcode variety.

## `sources/binutils-gdb/gas/testsuite/gas/crx/jscond_insn.s`
Purpose: positive CRX condition-jump and set-on-condition coverage (`jeq`..`jge`, `seq`..`sge`, `jump`). Each opcode gets a minimal single-register use site. Integration role: condition mnemonic table coverage.

## `sources/binutils-gdb/gas/testsuite/gas/crx/list_insn.s`
Purpose: register-list operand grammar coverage for CRX `push/pushx/pop/popx/popret/loadm/loadma/storm/storma`. It mixes GPR, special-register (`hi/lo`), and user-register (`uN`) lists. Study note: list mask encoding/parsing is the core feature here.

## `sources/binutils-gdb/gas/testsuite/gas/crx/load_stor_insn.s`
Purpose: extensive CRX load/store addressing-mode suite over byte/word/dword loads and stores, including immediate-to-memory stores. It covers absolute, base+disp, postincrement, scaled indexed, negative offsets, and large constants. Integration role: address syntax and size suffix encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/crx/misc_insn.s`
Purpose: wide CRX miscellaneous-opcode corpus spanning multiply/accumulate variants, sign/zero extensions, bit/rotate/popcount family, min/max/abs/neg, exceptions, `ram/rim`, and immediate rotates. Each label isolates one opcode family. Study note: good “table completeness” fixture rather than targeted edge-case test.

## `sources/binutils-gdb/gas/testsuite/gas/crx/no_op_insn.s`
Purpose: minimal CRX no-operand instruction coverage (`nop`, `retx`, `di`, `ei`, `wait`, `eiwait`). Integration role: baseline syntax and disassembly for zero-operand opcodes. Risk: intentionally no edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/crx/shift_insn.s`
Purpose: CRX shift instruction corpus over byte/word/dword sizes and immediate/register shift counts. It covers `sll*`, `srl*`, and `sra*`. Study note: immediate bases include octal/hex to stress literal parsing too.

## `sources/binutils-gdb/gas/testsuite/gas/csky/801_relax.s`
Purpose: CK801 branch-relaxation test for `jbf`/`jbt` across a >600-instruction gap. Labels `.L1/.L2` and the `.rept 600` body control distance. Integration role: CSKY relaxer coverage for bit-test branches.

## `sources/binutils-gdb/gas/testsuite/gas/csky/802j.s`
Purpose: small CK802J opcode acceptance test for `ipop`, `ipush`, `nie`, `nir`, and `jmpix`. Integration role: target-subset instruction table coverage. Study note: no distance/range tricks, just syntax.

## `sources/binutils-gdb/gas/testsuite/gas/csky/all.s`
Purpose: very broad CSKY v1-ish instruction encyclopedia spanning control flow, arithmetic, bit ops, loads/stores, immediates, PSR ops, DSP-ish ops, 64-bit ops, and aliases. The single `all` label anchors a dump-based golden corpus. Risk/study: breadth is high but it is not structured for pinpointing one failure class.

## `sources/binutils-gdb/gas/testsuite/gas/csky/bsr1.s`
Purpose: basic CSKY branch-to-self/local-label syntax coverage for `bsr`, `br`, `bt`, and `bf`. Minimal file used for output/reference tests. Integration role: short branch encoding sanity.

## `sources/binutils-gdb/gas/testsuite/gas/csky/bsr2.s`
Purpose: unresolved/global-target `bsr hello` coverage from a local label context. This isolates forward-symbol handling for `bsr`. Study note: intentionally tiny.

## `sources/binutils-gdb/gas/testsuite/gas/csky/csky_vdsp.s`
Purpose: large CSKY vector DSP corpus covering vector loads/stores, scalar-vector moves, lane moves/dups, unary/binary/ternary arithmetic, comparisons, permutations, saturation, shifts, multiplies, and many type/rounding suffixes. Symbols are only `vdsp_instructions`; the file is an opcode-table stress test. Risk/study: enormous syntax surface, so failures here often indicate parser or suffix dispatch bugs.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_all.s`
Purpose: broad CSKY v2 opcode corpus including 16/32-bit encodings, register classes up to `r31`, load/store/exclusive, branches, coprocessor ops, stack ops, bitfield ops, indexed loads, PSR ops, and more. It acts as a golden acceptance/disassembly sample for the v2 assembler frontend. Study note: this is the main “everything” smoke test for v2 syntax.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_ck803r2.s`
Purpose: targeted CK803R2 coverage for `bnezad` forward and backward. Labels `ck803r2` and `hello` create both directions. Integration role: confirms sub-architecture-specific branch opcode support.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_ck860.s`
Purpose: CK860-specific system/cache/TLB instruction coverage plus `ldex.w`/`stex.w`. Mnemonics like `tlbi.*`, `dcache.*`, `icache.*`, `bar.*`, and `sync.*` dominate. Study note: target feature gating is the main dependency.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_dsp.s`
Purpose: compact CSKY v2 DSP multiply-family coverage (`mulu`, `mulua`, `mulus`, `muls`, `mulsa`, `mulss`, etc.). Integration role: opcode acceptance for DSP extensions. Risk: narrow syntax only, no range tests.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_elrw.s`
Purpose: literal-relaxation/range test around `lrw` with a large `.rept 351` padding before `rte`. Integration role: verifies whether the literal form remains valid across distance and end-of-function context. Study note: small but layout-sensitive.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_float.s`
Purpose: positive CSKY v2 floating-point corpus for compares, moves, abs/neg, reciprocal/sqrt, conversions, and scalar/mixed register forms. It includes rounding-mode suffix variants like `.rn/.rz/.rpi/.rni`. Integration role: FPU parser and opcode encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_lrw.s`
Purpose: literal-load syntax coverage for `lrw`, `lrw16`, and `lrw32` with immediates, labels, and bracketed-label forms. Label `L1` provides a local symbol target. Study note: useful baseline for literal-pool operand grammar.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_mnolrw1.s`
Purpose: same source shape as `cskyv2_lrw.s`, likely paired with alternate assembler options in the harness to test behavior when `lrw` transformations are disabled. Visible source covers immediate and label literal loads only. Integration role: option-sensitive regression corpus.

## `sources/binutils-gdb/gas/testsuite/gas/csky/cskyv2_mnolrw2.s`
Purpose: duplicate literal-load corpus for a second mnolrw configuration variant. Same symbols and operand shapes as the prior file. Study note: usefulness depends on external harness options, not visible source differences.

## `sources/binutils-gdb/gas/testsuite/gas/csky/enhance_dsp.s`
Purpose: large enhanced-DSP corpus covering block loops (`bloop`), postindexed loads/stores, packed arithmetic/comparisons, clip/pack/extract/narrow ops, SIMD shifts, multiply-accumulate families, and lane duplication. Labels `.loop_start/.loop_end` define block-loop operands. Risk/study: very broad extension-suffix coverage; parser bugs here are often suffix-dispatch issues.

## `sources/binutils-gdb/gas/testsuite/gas/csky/java.s`
Purpose: tiny Java-extension opcode acceptance test (`bpop.h/.w`, `bpush.h/.w`). Integration role: architecture-extension gating. Study note: one of the smallest target-extension fixtures.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jbsr.s`
Purpose: single-instruction syntax check for `jbsr hello` to a local label. Integration role: opcode presence and relocation handling. Risk: no range or relaxation coverage.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jbt.s`
Purpose: `jbt` relaxation/range fixture with a far forward label created by `.rept 33*1024`. It also includes `jbt hello` for a nearby self-reference. Study note: directly exercises long-range branch transformation.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jbt_pic.s`
Purpose: same source as `jbt.s`, likely assembled under PIC-related harness settings to ensure `jbt` relaxation still works with PIC relocations. Visible dependencies are only the same local labels and large pad. Integration role: mode-sensitive branch relaxation.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jmpi1.s`
Purpose: positive `jmpi LABEL` self-target coverage bracketed by `bkpt`s. Integration role: immediate jump syntax/encoding baseline. Study note: minimal reference-case.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jmpi2.s`
Purpose: unresolved forward `jmpi LABEL2` coverage from `LABEL`. Integration role: relocation and symbol resolution path for immediate jumps. Risk: depends on harness expecting undefined-symbol behavior or object emission.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jmpi3.s`
Purpose: another self-target `jmpi LABEL` corpus, likely for a different option/ISA mode in the harness. Visible source just asserts syntax acceptance. Study note: duplicate shape indicates external configuration is the differentiator.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jmpiv2_1.s`
Purpose: v2-mode self-target `jmpi` fixture. Same minimal structure as earlier `jmpi` tests. Integration role: confirms opcode behavior under the v2 ISA frontend.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jmpiv2_2.s`
Purpose: second v2 `jmpi` configuration corpus with identical visible source. Likely paired to a different machine option. Study note: source alone offers no additional edge case.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jsriv2_1.s`
Purpose: positive `jsri LABEL` immediate subroutine-call syntax under one v2 configuration. Minimal `bkpt`+call body isolates the opcode. Integration role: relocation/encoding baseline.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jsriv2_2.s`
Purpose: duplicate `jsri` syntax corpus for another v2 configuration. Same visible semantics. Study note: harness options likely matter more than source text.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jsriv2_3.s`
Purpose: third `jsri` v2 test with the same minimal source. Integration role: cross-mode/regression coverage. Risk: not informative without harness context.

## `sources/binutils-gdb/gas/testsuite/gas/csky/jsriv2_4.s`
Purpose: fourth `jsri` variant, again likely paired to machine-option coverage rather than source differences. Visible code only tests self-call syntax. Study note: expect this to be run under a separate assembler configuration.

## `sources/binutils-gdb/gas/testsuite/gas/csky/pr28168.s`
Purpose: regression for PR 28168 around floating literal parsing in `flrwd fr0, 8.721012e+150`. Integration role: front-end float-token handling. Risk: extreme literal magnitude is the interesting input.

## `sources/binutils-gdb/gas/testsuite/gas/csky/trust.s`
Purpose: TrustZone/security-extension opcode coverage for `wsc`, `mfcr/mtcr` to security control registers, and `psrset/psrclr sie`. Integration role: extension-specific parser/encoder support. Study note: security register names are the key symbols.

## `sources/binutils-gdb/gas/testsuite/gas/csky/v1_float.s`
Purpose: CSKY v1 floating-point corpus with matrix/memory-ish forms (`fabsm`, `faddm`), scalar/double ops, comparisons, zero-comparisons, conversions, and moves. Labels `L0..L4` segment opcode families. Integration role: dense FPU syntax coverage for the older ISA generation.

## `sources/binutils-gdb/gas/testsuite/gas/csky/v2_float_part1.s`
Purpose: first half of a CSKY v2 floating/vector floating corpus covering register block stores/loads and arithmetic families across `m/d/s` types. Integration role: vector-register FPU instruction acceptance. Study note: useful for distinguishing block-memory forms from arithmetic forms.

## `sources/binutils-gdb/gas/testsuite/gas/csky/v2_float_part2.s`
Purpose: second floating corpus focused on immediate-float load/move instructions (`flrws`, `flrwd`, `fmovis`, `fmovid`) and architecture subsets (`only_in_803_807`, `only_in_807`). Integration role: sub-architecture-specific float-immediate parsing.

## `sources/binutils-gdb/gas/testsuite/gas/csky/v2_tls_gd.s`
Purpose: positive TLS general-dynamic sequence using `xxx@TLSGD32`, `grs`, GOT/PLT addressing, and `__tls_get_addr@PLT`. Integration role: relocation suffix parsing and expected compiler-style TLS stub emission. Study note: this is a realistic codegen pattern, not synthetic syntax only.

## `sources/binutils-gdb/gas/testsuite/gas/csky/v2_tls_ie.s`
Purpose: positive initial-exec TLS sequence using `xxx@GOTTPOFF`, `grs`, load through GOT, and store via `tls` base. Integration role: validates IE relocation syntax in realistic usage.

## `sources/binutils-gdb/gas/testsuite/gas/csky/v2_tls_ld.s`
Purpose: positive local-dynamic TLS sequence using `xxx@TLSLDM32`, `__tls_get_addr@PLT`, and `xxx@TLSLDO32`. It models compiler-emitted LD access. Study note: combines two distinct TLS relocation classes in one fixture.

## `sources/binutils-gdb/gas/testsuite/gas/csky/v2_tls_le.s`
Purpose: simplest local-exec TLS relocation coverage with `xxx@TPOFF` and a store through `tls`. Integration role: baseline LE TLS syntax. Risk: tiny but useful as a focused relocation check.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-001.s`
Purpose: positive D10V indirect-addressing matrix covering plain indirect, postincrement, postdecrement, stack-pointer forms, predecrement stores to `sp`, and displacement addressing. `main` ends with `jmp r13`, matching D10V function-return convention in these tests. Study note: this is the accepted baseline that the following numbered negatives compare against.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-002.s`
Purpose: negative D10V addressing test for unsupported `ldb r0,@r2+`. Integration role: one-invalid-form-per-file granularity used by this testsuite. Study note: isolates byte-load postincrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-003.s`
Purpose: negative test for unsupported `ldub r0,@r2+`. It parallels `address-002.s` for unsigned byte loads. Integration role: operand-form validation.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-004.s`
Purpose: negative test for unsupported `stb r0,@r2+`. Study note: confirms byte stores do not inherit word-load/store postincrement legality.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-005.s`
Purpose: negative test for unsupported `ldb r0,@r2-` postdecrement byte load. Integration role: mode-specific address validator.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-006.s`
Purpose: negative test for unsupported `ldub r0,@r2-`. Same role as above for unsigned byte loads. Study note: fine-grained coverage avoids ambiguity in diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-007.s`
Purpose: negative test for unsupported `stb r0,@r2-`. Integration role: byte-store postdecrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-008.s`
Purpose: negative test for unsupported preincrement `ldb r0,@+r2`. Study note: D10V only permits a narrow set of update modes, and this fixture pins one forbidden variant.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-009.s`
Purpose: negative test for unsupported `ldub r0,@+r2`. Integration role: unsigned-byte counterpart to `address-008.s`.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-010.s`
Purpose: negative test for unsupported `ld r0,@+r2`. Study note: even word loads disallow preincrement here.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-011.s`
Purpose: negative test for unsupported `ld2w r0,@+r2`. Integration role: multiword load preincrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-012.s`
Purpose: negative test for unsupported `stb r0,@+r2`. Integration role: preincrement store rejection at byte width.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-013.s`
Purpose: negative test for unsupported `st r0,@+r2`. Study note: word-store preincrement case.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-014.s`
Purpose: negative test for unsupported `st2w r0,@+r2`. Integration role: preincrement rejection for multiword stores.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-015.s`
Purpose: negative test for unsupported predecrement `ldb r0,@-r2`. Study note: complements preincrement negatives.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-016.s`
Purpose: negative test for unsupported `ldub r0,@-r2`. Integration role: unsigned-byte predecrement validation.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-017.s`
Purpose: negative test for unsupported `ld r0,@-r2`. Study note: word-load predecrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-018.s`
Purpose: negative test for unsupported `ld2w r0,@-r2`. Integration role: multiword-load predecrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-019.s`
Purpose: negative test for unsupported `stb r0,@-r2`. Study note: byte-store predecrement case.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-020.s`
Purpose: negative test for unsupported `st r0,@-r2`. Integration role: word-store predecrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-021.s`
Purpose: negative test for unsupported `st2w r0,@-r2`. Study note: multiword-store predecrement case.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-022.s`
Purpose: negative test for unsupported `ldb r0,@sp+`. Integration role: stack-pointer byte-load postincrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-023.s`
Purpose: negative test for unsupported `ldub r0,@sp+`. Study note: unsigned-byte stack-pointer update rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-024.s`
Purpose: negative test for unsupported `stb r0,@sp+`. Integration role: byte-store postincrement on `sp` must fail.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-025.s`
Purpose: negative test for unsupported `ldb r0,@sp-`. Study note: stack-pointer byte-load postdecrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-026.s`
Purpose: negative test for unsupported `ldub r0,@sp-`. Integration role: unsigned-byte stack-pointer postdecrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-027.s`
Purpose: negative test for unsupported `stb r0,@sp-`. Study note: byte-store stack update validation.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-028.s`
Purpose: negative test for unsupported `st r0,@sp-`. Integration role: word-store stack-pointer postdecrement rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-029.s`
Purpose: negative test for unsupported `st2w r0,@sp-`. Study note: multiword-store stack-pointer update rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-030.s`
Purpose: negative test for unsupported `ldb r0,@+sp`. Integration role: preincrement stack-pointer byte-load rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-031.s`
Purpose: negative test for unsupported `ldub r0,@+sp`. Study note: unsigned-byte version of the above.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-032.s`
Purpose: negative test for unsupported `ld r0,@+sp`. Integration role: word-load preincrement on stack pointer.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-033.s`
Purpose: negative test for unsupported `ld2w r0,@+sp`. Study note: multiword load preincrement on `sp`.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-034.s`
Purpose: negative test for unsupported `stb r0,@+sp`. Integration role: byte-store preincrement stack form rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-035.s`
Purpose: negative test for unsupported `st r0,@+sp`. Study note: word-store preincrement on `sp`.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-036.s`
Purpose: negative test for unsupported `st2w r0,@+sp`. Integration role: multiword-store preincrement on stack pointer.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-037.s`
Purpose: negative test for unsupported `ldb r0,@-sp`. Study note: predecrement byte load on stack pointer is illegal here.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-038.s`
Purpose: negative test for unsupported `ldub r0,@-sp`. Integration role: unsigned-byte predecrement stack load rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-039.s`
Purpose: negative test for unsupported `ld r0,@-sp`. Study note: word-load predecrement stack form.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-040.s`
Purpose: negative test for unsupported `ld2w r0,@-sp`. Integration role: multiword-load predecrement stack form rejection.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/address-041.s`
Purpose: negative test for unsupported `stb r0,@-sp`. Study note: final byte-store predecrement stack rejection, completing the matrix.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/control-001.s`
Purpose: positive control-register alias coverage for `mvfc`/`mvtc` using raw `crN` names and semantic aliases like `psw`, `bpc`, `rpt_c`, and `iba`. Integration role: validates control-register naming table and bidirectional moves.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/error-001.s`
Purpose: baseline non-error file for the dump-test harness. It contains only `mv r0,r1`, so any harness failure here points outside target semantics. Study note: explicitly called a baseline in comments.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/error-002.s`
Purpose: simple operand-error fixture with `mv r0,0`, used to exercise harness-side error matching. Integration role: regression for the test framework as much as for GAS. Study note: comment says it is “not really an error” test in feature terms, but a harness test.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/immediate-001.s`
Purpose: positive immediate-operand coverage for many D10V ops (`ldi`, `addi`, bit-immediates, `rac/rachi`, shifts, `trap`, `tst0i/tst1i`) with boundary values. Integration role: immediate encoding widths and signedness parsing. Study note: includes accepted edge values like `0x10` where opcode permits them.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/immediate-002.s`
Purpose: constant-symbol immediate coverage via `.set VALUE,0x1234` and `ldi r0,VALUE`. Integration role: expression substitution in immediate operands. Risk: intentionally trivial beyond symbol folding.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/immediate-003.s`
Purpose: relocation-bearing immediate syntax for `ldi.l r0,sym`. Integration role: long-immediate relocation acceptance. Study note: this is about symbol-valued immediates, not numeric ranges.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/immediate-004.s`
Purpose: negative immediate test with undefined/nonconstant `bad_value` in `btsti`. Integration role: immediate semantic validation. Study note: isolates one opcode family.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/immediate-005.s`
Purpose: negative immediate test for symbolic `bad_value` in `rac`. Integration role: accumulator-shift immediate validation.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/immediate-006.s`
Purpose: address-as-immediate coverage where `ldi r0,str1` loads a symbol from `.rodata` containing strings. Integration role: relocation acceptance from non-text sections. Study note: useful for symbol resolution across sections.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/immediate-007.s`
Purpose: control-flow/immediate interaction test for `repi 2,bar` with a short run of `nop`s before label `bar`. Integration role: repeat-block operand parsing and layout handling. Risk: likely range-sensitive if instruction size assumptions change.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/inst.s`
Purpose: mixed D10V instruction corpus plus VLIW syntax (`->`, `||`, `<-`) and section switching. It also specifically distinguishes `sachi/sac` from `rachi/rac` in disassembly. Integration role: broad parser/disassembler smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-001.s`
Purpose: packing/slotting test that sequences control-flow instructions with adjacent `ldi` to check how GAS inserts or preserves packing. Labels `L0/L1` break the sequences. Study note: branch/control instructions here are the packing hazard.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-002.s`
Purpose: packing behavior across different executable sections (`s1`, `s2`). It contrasts a lone instruction with explicit parallel groups in another section. Integration role: section boundaries should not corrupt VLIW packing logic.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-003.s`
Purpose: packing test where one section already contains a parallel pair before switching sections. It checks section-local packing state carryover. Study note: sensitive to assembler internal state resets.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-004.s`
Purpose: packing test across repeated `.section s1,"ax"` uses. Integration role: verifies reopening the same section preserves valid packing behavior and symbol placement.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-005.s`
Purpose: more realistic packed-code example with data objects, function metadata, loads from data, loops, and mixed arithmetic/control flow. Symbols `in_data`, `foo`, and `func_a` create a mini-program. Study note: useful for integrated packing plus relocation behavior.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-006.s`
Purpose: explicit test that sequence-control operands (`bl`, `jl`, `trap`, `sleep`, `wait`, `stop`, `dbt`, `bra`, `jmp`, `rte`, `rtd`) require packing with inserted `nop`s. Each test pairs a control op with `ldi r0,#1`. Integration role: hazard resolution by the assembler.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-007.s`
Purpose: debug-info-related packing behavior test, as comments explain `-gstabs --no-gstabs-packing` inserts nops while other modes do not. Visible source is a sequence of `ldi.{l,s}` and `jmp`. Study note: harness options, not source shape, determine expected packed output.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing.s`
Purpose: main D10V VLIW packing matrix across MU/IU/IM combinations and all three separators (`||`, `->`, `<-`). Labels encode intended functional-unit pairings (`FM00_IU_MU`, etc.). Integration role: core packer legality/ordering coverage.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/label-001.s`
Purpose: large D10V label/alignment stress test with dozens of aligned labels and a very long NOP region before `.L_error` references. It likely exercises long label references and alignment/packing around `ldi r0,#.L_error` and `brf0t .L_error`. Risk/study: layout scale is the test, not opcode diversity.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-001.s`
Purpose: warning test for `mvfc r0,cr6`. Integration role: control-register access diagnostics for special/reserved registers. Study note: one warning per file makes matching precise.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-002.s`
Purpose: warning test for `mvtc r0,cr6`. Same diagnostic class as above but opposite direction. Integration role: write-side register warning coverage.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-003.s`
Purpose: warning test for `mvfc r0,cr12`. Study note: another reserved/special control-register read case.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-004.s`
Purpose: warning test for `mvtc r0,cr12`. Integration role: symmetric write-side warning.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-005.s`
Purpose: warning test for `mvfc r0,cr13`. Study note: continues control-register warning matrix.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-006.s`
Purpose: warning test for `mvtc r0,cr13`. Integration role: control-register write warnings.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-007.s`
Purpose: duplicate `mvfc r0,cr13` warning fixture, likely under a distinct harness condition. Visible source only exercises the same read-warning path. Study note: external test metadata probably differentiates it.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-008.s`
Purpose: warning test for `mvfc r0,cr15`. Integration role: coverage for another special control register.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-009.s`
Purpose: warning test for `mvtc r0,cr15`. Study note: write-direction pair of the previous file.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-010.s`
Purpose: warning test for `mvfc r0,cr4`. Integration role: diagnostic coverage for reading `dpsw` via raw CR number.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-011.s`
Purpose: warning test for `mvtc r0,dpsw`, using the alias comment `cr4=dpsw`. Study note: ensures aliases trigger the same warning path.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-012.s`
Purpose: warning test for `mvfc r0,cr5`. Integration role: read warning for `dpc`/raw CR number.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-013.s`
Purpose: warning test for `mvtc r0,dpc`, the alias of `cr5`. Study note: alias-vs-raw-name warning parity.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-014.s`
Purpose: non-warning packing example showing `btsti` does not modify `r1`, so pairing with `ld r1,@r2+` or `add r1,r2` should not create a resource conflict warning. Integration role: negative control for warning emission.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-016.s`
Purpose: warning test for F-flag conflict in a parallel pair of `cmpeqi` instructions. Integration role: hazard diagnostics in VLIW packing.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-017.s`
Purpose: warning test for C-flag conflict from parallel `add` instructions. Study note: each instruction writes the carry/condition state.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-018.s`
Purpose: warning test for C-flag conflict from parallel `sub` instructions. Integration role: arithmetic hazard diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-019.s`
Purpose: warning test for destination-register conflict in `add r0,r1 || mv r0,r2`. Study note: verifies register write-after-write detection in the packer.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/align.s`
Purpose: D30V alignment handling across `.text` and `.data`, mixing `.align 3/4` and section switches. It checks that aligned code placement survives section transitions. Integration role: alignment directive semantics on a VLIW target.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/array.s`
Purpose: array-style symbol-plus-small-offset expression coverage (`__foo+0..8`) in `add` instructions. Integration role: relocation/addend handling for nearby data symbol references. Study note: offsets deliberately walk byte positions through an integer array.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/bittest.s`
Purpose: D30V packing-rule test that bit operations (`BCLR/BNOT/BSET/BTST`) should not be placed in the IU unless explicitly requested, where warnings are expected. It mixes these ops with `nop`, `moddec`, and `joinll`. Integration role: target-specific functional-unit legality diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/guard-debug.s`
Purpose: guarded-execution syntax test under debug assembly mode, where comments say `-g` should disable VLIW packing. It covers guard suffixes `/al`, `/tx`, `/fx`, `/xt`, `/xf`, `/tt`, `/tf`. Study note: compares against `guard.s` with different packing expectations.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/guard.s`
Purpose: positive D30V guarded-execution syntax test, including case-insensitivity of opcode and guard suffixes. The repeated `add` variants exist to confirm parser normalization. Integration role: guarded opcode modifier parsing.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/inst.s`
Purpose: huge D30V opcode corpus spanning arithmetic, compares, branches, loads/stores with varied addressing modes, MAC/multiply families, system register moves, saturation/shift/rotate, traps, and VLIW syntax/section switching. It is the main D30V opcode-table smoke test. Risk/study: breadth is high; layout comments indicate some disassembly-specific concerns too.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/label-debug.s`
Purpose: label-alignment test under debug assembly; comments say labels should land on 8-byte boundaries. The sequence `bra.s/tx _abc || nop` plus an inserted `.word` stresses bundle alignment. Integration role: label placement with debug-induced serialization.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/label.s`
Purpose: non-debug counterpart to `label-debug.s`, checking 8-byte label alignment in normal packed assembly. Integration role: bundle boundary handling around short branches and literal words.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/mul.s`
Purpose: restricted-sequence hazard test for consecutive IU multiplies from two groups: `(mul/mac/...)` and `(mulhxpp/mulx2h/mul2h)`. The comments define which orderings should be disallowed or allowed. Integration role: pipeline/hazard checking in the scheduler/packer.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/opt.s`
Purpose: D30V optimization/auto-parallelization test assembled with `-O`, covering flag dependencies, control-flow serialization, memory dependencies, postincrement/decrement hazards, conditional execution, and required nop insertion after pipeline clashes. Labels mark explicit prohibited cases. Study note: this is one of the richest packer/scheduler regression files in the set.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/reloc.s`
Purpose: D30V relocation and branch/jump range corpus with text/data symbols, unknown symbols, near/far branches, and local data references like `longzero`. It mixes `.data`, `.text`, `.space`, and many branch variants. Integration role: relocation emission and branch fixup behavior.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/serial.s`
Purpose: warning/diagnostic file for right-subinstructions that will never execute after serializing ops like `trap`, `dbt`, `rtd`, and `reit`. It also marks `mvtsys` cases as OK. Integration role: unreachable-right-slot detection.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/serial2.s`
Purpose: validity matrix for serial branches and guarded branches in paired `->` bundles. It shows when plain `bra/bsr` make the right side invalid and when guarded `/tx` versions make it valid. Study note: control-flow guard semantics are the key feature.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/serial2O.s`
Purpose: same serial-execution matrix as `serial2.s`, likely under optimized assembly settings. Visible source is identical, so harness configuration probably changes expected handling. Integration role: mode-specific scheduler validation.

## `sources/binutils-gdb/gas/testsuite/gas/d30v/warn_oddreg.s`
Purpose: warning file for odd register targets on multiword instructions (`ld2w`, `ld4bh`, `st2w`, `mulx2h`, etc.). Each line places an odd-numbered destination like `r1`. Integration role: operand-shape diagnostics tied to register alignment.

## `sources/binutils-gdb/gas/testsuite/gas/dlx/branch.s`
Purpose: DLX branch/jump syntax corpus with local numeric labels (`1b/0f` style), named labels, `break`/`trap` label operands, register-indirect returns, and PC-relative expressions inside loads. Integration role: branch parser and relocation handling baseline. Study note: mixes instruction aliases like `return`, `ret`, and `retr`.

## `sources/binutils-gdb/gas/testsuite/gas/dlx/itype.s`
Purpose: DLX I-type immediate corpus covering arithmetic/logical immediates, shifts with label expressions, signed/unsigned compares, and `mov/movu`. It mixes register naming styles (`$3`, `r3`, `%3`, `at`). Integration role: parser normalization plus immediate expression handling.

## `sources/binutils-gdb/gas/testsuite/gas/dlx/lhi.s`
Purpose: high/low-part immediate syntax coverage for `lhi/lui/sethi` and `%hi/%lo` expressions involving local labels and character arithmetic. Integration role: reloc expression parsing for split immediates. Study note: `mov r4,%hi(.)` tests current-location handling explicitly.

## `sources/binutils-gdb/gas/testsuite/gas/dlx/load.s`
Purpose: DLX load syntax corpus with `%hi(...)` relocations, varied bracket/register syntaxes, local numeric labels, literal data blocks, and `ldst*` variants. Integration role: load-address expression parsing and relocation addends. Risk/study: mixes code/data proximity intentionally.

## `sources/binutils-gdb/gas/testsuite/gas/dlx/lohi.s`
Purpose: focused `%hi/%lo` test on large addends (`.L1 + 200000`, `.L1 + 200000000`) to ensure split relocation math works for large constants. Integration role: high/low-part calculation correctness.

## `sources/binutils-gdb/gas/testsuite/gas/dlx/rtype.s`
Purpose: DLX R-type opcode corpus covering arithmetic, compares, and special-register moves (`mvts`, `mvfs`) with mixed register syntaxes. Integration role: parser flexibility and opcode-table coverage. Study note: repeated compare block suggests disassembly normalization checks.

## `sources/binutils-gdb/gas/testsuite/gas/dlx/store.s`
Purpose: DLX store-expression corpus with direct symbols, `%hi(symbol)`, local-label arithmetic, character arithmetic, and delayed `nop`. Integration role: store operand relocation/addend parsing.

## `sources/binutils-gdb/gas/testsuite/gas/elf/attach-1.s`
Purpose: positive ELF group-attachment test showing `.attach_to_group foo.group` can attach an already-defined `.text` section to a previously defined group section. The group is created via `.section foo, "G", %progbits , foo.group`. Integration role: section-group metadata directives.

## `sources/binutils-gdb/gas/testsuite/gas/elf/attach-2.s`
Purpose: ordering variant where `.attach_to_group foo.group` appears before the group section definition, on section `bar`. It checks deferred/forward attachment handling. Study note: demonstrates group existence need not precede attachment.

## `sources/binutils-gdb/gas/testsuite/gas/elf/attach-err.s`
Purpose: negative `.attach_to_group` diagnostics: reattaching an already attached section and omitting the group name should error, while attaching to a nonexistent group name is allowed. Integration role: directive argument validation.

## `sources/binutils-gdb/gas/testsuite/gas/elf/bad-group.s`
Purpose: malformed group/section metadata test involving mixed `.text.*`, exception table, and a COMDAT `.data.foo` group section. Integration role: ensures GAS diagnoses or safely handles inconsistent group context in emitted ELF metadata.

## `sources/binutils-gdb/gas/testsuite/gas/elf/bad-section-flag.s`
Purpose: invalid section-flag parser test using bogus characters in `.section` and `.pushsection` flag strings (`"z~&q"`, `"a!"`). Integration role: ELF section-flag validation.

## `sources/binutils-gdb/gas/testsuite/gas/elf/bad-size.s`
Purpose: size-directive edge case where `_test_nop` is defined in `.text`, code switches to another executable section, then `.size _test_nop, .-_test_nop` is emitted. Integration role: cross-section size calculation diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/elf/bignums.s`
Purpose: tests that very large integer literals work both when represented internally as ordinary 64-bit constants and when promoted to bignum storage. It emits them into `.byte` and `.hword`, including absurdly long values. Study note: comments explicitly tie behavior to host word size.

## `sources/binutils-gdb/gas/testsuite/gas/elf/bss-prev.s`
Purpose: `.previous` behavior test when switching from `.text` to `.data` to `.bss`, then returning. The final `.byte 1` should land back in the prior section. Integration role: section-stack tracking for NOBITS sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/bss-subsect.s`
Purpose: subsection-ordering test within `.bss` using `.bss`, `.bss 2`, and `.bss 1` plus alignments and skips. Integration role: subsection sorting/offset handling for NOBITS sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/bss.s`
Purpose: broad `.bss`/NOBITS behavior test via macro `bss`, covering directives that should or should not be allowed in BSS-like sections, alignment, strings, LEB128s, fills, and dot-relative values. It repeats the macro in plain `.bss`, custom writable sections, a `%nobits` private section, and `.struct`. Risk/study: this is a policy/section-semantic test more than an opcode one.

## `sources/binutils-gdb/gas/testsuite/gas/elf/common1.s`
Purpose: symbol-attribute ordering test with `.weak foobar` before `.comm foobar,30`. Integration role: ELF symbol table semantics for common+weak combinations.

## `sources/binutils-gdb/gas/testsuite/gas/elf/common2.s`
Purpose: same common/weak combination but in reverse order. Study note: verifies order independence of final symbol attributes.

## `sources/binutils-gdb/gas/testsuite/gas/elf/common3.s`
Purpose: `.comm`/`.lcomm` alignment argument coverage, including expressions in size/alignment fields and conditional third-argument support for `.lcomm`. Integration role: symbol allocation metadata parsing.

## `sources/binutils-gdb/gas/testsuite/gas/elf/common4.s`
Purpose: `.tls_common foobar,30,4` coverage for TLS common symbols. Integration role: TLS symbol allocation metadata. Study note: minimal but distinct from normal `.comm`.

## `sources/binutils-gdb/gas/testsuite/gas/elf/common5a.s`
Purpose: interaction test between `.set foo1,foo`, `.globl foo1`, and `.comm foo,8,8` with alias-before-common ordering. Integration role: alias/common/global symbol resolution.

## `sources/binutils-gdb/gas/testsuite/gas/elf/common5b.s`
Purpose: same alias/common/global interaction but with `.comm` first. Study note: order sensitivity is the test axis.

## `sources/binutils-gdb/gas/testsuite/gas/elf/common5c.s`
Purpose: alias-before-common without `.globl`, checking local alias handling for a common symbol. Integration role: symbol visibility defaults with aliases.

## `sources/binutils-gdb/gas/testsuite/gas/elf/common5d.s`
Purpose: common-before-alias variant of the previous case. Study note: completes the ordering matrix.

## `sources/binutils-gdb/gas/testsuite/gas/elf/data-prev.s`
Purpose: `.previous` behavior after entering a custom alloc section then switching to `.data`. The final `.byte 1` should return to that prior custom section, not `.text`. Integration role: prior-section stack correctness.

## `sources/binutils-gdb/gas/testsuite/gas/elf/data-subsect.s`
Purpose: `.data` subsection ordering test with `.data`, `.data 2`, `.data 1`, alignments, and emitted bytes. Integration role: subsection sort and placement behavior in PROGBITS data sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-3-func.s`
Purpose: DWARF function-symbol test with optional `LOCAL`/`GLOBAL` preprocessing paths, function-sized labels, and deliberately incomplete symbol declarations (`efunc3` type only). Integration role: assembler emission of function symbols and sizes for debug consumers. Study note: visibility macros alter which symbols exist.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-4-cu.s`
Purpose: minimal DWARF compilation-unit/line-table marker test using `.file 1`, `.loc_mark_labels 1`, and two global functions with `%function` type and `.size`. Integration role: label marking for debug line generation.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-cu.s`
Purpose: same visible source shape as `dwarf-4-cu.s`, likely paired to DWARF-5-specific expectations in the harness. Integration role: compilation-unit metadata generation under a newer DWARF mode.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-dir0.s`
Purpose: manual DWARF-5 `.file 0/1/2` directory-entry emission test, including relative paths, split directory/name form, and MD5 checksum syntax. It interleaves `.text` data to create line-table references. Study note: focuses on line-file table encoding, not assembler-generated debug info.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-file0-2.s`
Purpose: explicit DWARF-5 debug-section assembly where `.file 0 "/example" "test.c"` is used inside a CU for a simple global `x`. It manually emits `.debug_info`, `.debug_abbrev`, `.debug_aranges`, and string tables. Integration role: verifies file-0 semantics and line-string references.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-file0-3.s`
Purpose: similar manual DWARF-5 construction, but with a full-path source name and separate current/working directory handling through `.file 0 "/current/directory" "/full/path/test.c"`. Study note: path normalization differences are the core case.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-file0.s`
Purpose: compact file-table syntax test covering `.file 0`, `.file 1`, implicit `.file "master source file"`, and split directory/name plus MD5 entry. Integration role: file table state machine and path forms.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-irp.s`
Purpose: DWARF line/file handling across macro-like repetition constructs `.irp`, `.irpc`, and `.rept`, with sections/subsections named from iteration variables. Integration role: debug line/file attribution through repeated expansions. Study note: explicit `#line`-style comments are part of the test.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-loc0.s`
Purpose: `.loc` with file 0 test, including `view 0` assertions at `_start`. It checks that file-0 locations are handled in emitted debug line data. Integration role: special file index semantics.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-macro-include.inc`
Purpose: included macro definition file containing `m1` that emits a `.nop`. Integration role: source-location and include-stack behavior when macros come from included files. Study note: no standalone assembly role.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-macro-include.s`
Purpose: include-driven macro expansion test that imports `dwarf-5-macro-include.inc` and invokes `m1` three times. Integration role: DWARF macro/file tracking across includes.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-macro.s`
Purpose: macro-expansion debug-line test with three macros: plain `m1`, line-resetting `m2` using `.file/.line`, and `m3` using a `#line` directive comment. Integration role: source-location attribution through macro bodies.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-nop-for-line-table.s`
Purpose: minimal `.text` payload for line-table generation tests, just two `.nop`s. Integration role: baseline object with executable bytes for DWARF-5 line output.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-1.s`
Purpose: hand-authored DWARF2 compilation unit with one function, full `.debug_info`, `.debug_line`, and `.debug_abbrev` sections. Symbols like `.Lbegin_func_cu1` and `.Ltype_int` model a realistic CU. Study note: this is foundational manual-debug-info coverage.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-10.s`
Purpose: view-numbering zero-assert failure test with a zero-sized `.balign 8` after a `view 0` location. Comments explain why `.loc 1 2 view 0` should fail while the later aligned case is valid. Integration role: assembler-side DWARF view bookkeeping diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-11.s`
Purpose: similar view-numbering zero-assert test, but using a nonzero-sized align. It checks that a later `view 0` after real padding is valid or invalid per encoded address movement. Study note: contrasts zero-sized vs nonzero-sized alignment effects.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-12.s`
Purpose: forced view-reset test in a single frag via `.loc ... view -0` and subsequent symbolic `.L1` reference emitted in `.rodata`. Integration role: special negative-zero view syntax handling.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-13.s`
Purpose: forced view-reset after a nonzero-sized align, mirroring `dwarf2-12.s` but with actual padding before reset. Study note: checks that reset logic works across frag boundaries caused by alignment.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-14.s`
Purpose: forced view-reset after a zero-sized align. Integration role: ensures reset syntax is independent of whether alignment emitted bytes. Risk/study: subtle frag/view interaction case.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-15.s`
Purpose: forced view-reset after emitted code in the same frag. It places `.loc view -0` immediately after a `.quad 0`. Study note: complements the earlier alignment-based reset tests.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-16.s`
Purpose: view-numbering continuation test after a zero-sized align; `view .L1` should reflect current continuity, not a reset. Integration role: positive counterpart to the forced-reset cases.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-17.s`
Purpose: same continuation concept after a nonzero-sized align. The `.balign 16` should reset/increment view state according to emitted address movement. Study note: another boundary-condition line-table test.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-18.s`
Purpose: view numbering after a view-less `.loc`; subsequent symbolic views `.L1` and `.L2` are emitted to `.rodata`. Integration role: assembler default view progression when no explicit view is given.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-19.s`
Purpose: continuity test for DWARF views across `.text` subsections 0/1/2 with shared addresses and emitted `.uleb128` view references in `.rodata`. Study note: subsection switching is the distinctive edge case.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-2.s`
Purpose: COMDAT/grouped variant of the hand-authored DWARF2 test, placing code and debug sections in `foo` COMDAT groups. Integration role: debug-section grouping and linkonce behavior with manual DWARF sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-20.s`
Purpose: alloc/nonalloc and executable/nonexecutable section mix using `.nop 16` in different section types. Integration role: line/debug state and section-class handling across varied ELF section flags.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-21.s`
Purpose: `.text` subsection ordering test with subsections 0,1,3,2 each containing `.nop 16`. Integration role: ordering and debug mapping across text subsections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-3.s`
Purpose: manual debug-section/object emission around a GNU warning section, init array, and associated debug info. Symbols `_evoke_link_warning_foo` and `init_array` are described in emitted DIEs. Study note: unusual because debug info references a linker-warning object.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-4.s`
Purpose: degenerate minimal debug section setup with only empty `.debug_abbrev` and anchors. Integration role: assembler robustness with almost-empty DWARF sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-5.s`
Purpose: broad DWARF view-numbering test across `.loc`, alignment, `.org`, function boundaries, and push/popsection transitions. Symbolic views `.L2`, `.L4`, etc. are emitted into `.rodata`. Study note: one of the central modern DWARF view tests.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-6.s`
Purpose: manual `.debug_line` program that encodes explicit view increments/resets through `DW_LNS_copy`, `advance_pc`, `fixed_advance_pc`, and special opcodes. Integration role: line-table decoder/reference test.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-7.s`
Purpose: forced view-reset test across a section switch from `.text` to `.rodata` and back before a function `func`. Integration role: view reset semantics with non-code-section interruption.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-8.s`
Purpose: zero-assert checking in the same frag: two consecutive `.loc ... view 0` before emitted code should trigger the strictness path. Study note: simplest failing view-zero scenario.

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf2-9.s`
Purpose: zero-assert checking across different frags, with a `.rodata` emission between two `view 0` locations. Integration role: ensures frag boundaries do not hide bad zero-view assertions.

## `sources/binutils-gdb/gas/testsuite/gas/elf/ehopt0.s`
Purpose: `.eh_frame` optimization/reference test with hand-authored CIE/FDE, explicit lengths, and PC-range fields derived from `LFB1`, `L1`, and `LFE1`. Integration role: assembler handling of EH frame expressions and alignment.

## `sources/binutils-gdb/gas/testsuite/gas/elf/entsize.s`
Purpose: section entity-size syntax coverage for mergeable (`M`), string (`S`), custom (`E`), and NOBITS sections with explicit element sizes. Integration role: `.section` argument parsing and `sh_entsize` emission. Study note: includes both standard and custom flag letters.

## `sources/binutils-gdb/gas/testsuite/gas/elf/equ-reloc.s`
Purpose: relocation behavior with `.set` aliases that change over time (`x1`, `x2`, `z2`) and references emitted before/after redefinition. Integration role: symbol value binding and relocation choice when aliases are rebound.

## `sources/binutils-gdb/gas/testsuite/gas/elf/equ-rept.s`
Purpose: `.equiv` plus `.rept` interaction test where repeat count `n` is an expression using labels and another `equiv` symbol `null`. Integration role: constant-expression folding before repeat expansion. Study note: `.print` makes the result observable in harness output.

## `sources/binutils-gdb/gas/testsuite/gas/elf/file-2.s`
Purpose: repeated `.file` directive coverage interleaved with local labels. Integration role: file-number/name state changes for debug info without actual `.loc` use. Study note: each label marks a file-state boundary.

## `sources/binutils-gdb/gas/testsuite/gas/elf/file.s`
Purpose: string-handling and target-quirk test for unusual `.file` names containing `~`, `#`, case changes, `:`, brackets, braces, slashes, and repeated `file.s`. Comments mention target-specific behaviors (m68k, ia64, mmix, thumb, xtensa). Integration role: file-name parsing and escaping.

## `sources/binutils-gdb/gas/testsuite/gas/elf/group0.s`
Purpose: positive COMDAT group test with two sections `.foo` and `.bar` sharing group signature `.foo_group`. Integration role: grouped section metadata and signature reuse.

## `sources/binutils-gdb/gas/testsuite/gas/elf/group1.s`
Purpose: minimal grouped `.text` section in COMDAT `.foo_group`. Study note: simplest executable-section group case.

## `sources/binutils-gdb/gas/testsuite/gas/elf/group2.s`
Purpose: line-directive and COMDAT interaction test where `.text.startup` is first declared grouped, then redeclared ungrouped with `.loc` and `.org`. Integration role: section redefinition/group consistency.

## `sources/binutils-gdb/gas/testsuite/gas/elf/group3.s`
Purpose: grouped function/data interaction where `.bar` contains a relocation to grouped symbol `foo`. Integration role: relocations across sections within one COMDAT group.

## `sources/binutils-gdb/gas/testsuite/gas/elf/groupauto.s`
Purpose: automatic section-type/flag inference test using `?` section syntax, plus grouped `.text` and a pushed note section. Integration role: parser support for shorthand flags and auto section kind resolution. Study note: the note section also checks nested push/pop behavior.

## `sources/binutils-gdb/gas/testsuite/gas/elf/ifunc-1.s`
Purpose: ELF `STT_GNU_IFUNC` type transition test where `foo` is first emitted as a normal function with size, then retagged `%gnu_indirect_function`, while `__GI_foo` is set equal to it. Integration role: symbol type mutation and aliasing.

## `sources/binutils-gdb/gas/testsuite/gas/elf/line.s`
Purpose: line-number diagnostics test across macros, `.file/.line`, `.warning`, `.irp`, and `.rept`. Messages include macro arguments so the harness can verify source location attribution. Study note: this is about warning provenance, not object bytes.

## `sources/binutils-gdb/gas/testsuite/gas/elf/line2.inc`
Purpose: include file defining macro `mac` that emits a warning and a `.nop`. Integration role: include-stack location tracking for warnings/macros.

## `sources/binutils-gdb/gas/testsuite/gas/elf/line2.s`
Purpose: include-driven warning/line test that loads `line2.inc` and invokes `mac` again. Integration role: file/line attribution for included macros invoked both inside and outside the include.

## `sources/binutils-gdb/gas/testsuite/gas/elf/missing-build-notes.s`
Purpose: section-presence fixture with a used `.text` and an unused `.text.unused` executable section. Integration role: likely tied to build-note or section-retention diagnostics in the harness. Visible source itself is minimal.

## `sources/binutils-gdb/gas/testsuite/gas/elf/pr14891.s`
Purpose: regression for a section-switching bug where symbol `bar` is defined after moving from unnamed `foo` section to `bar` section. Integration role: robust handling of section names that shadow symbols and mid-file switches.

## `sources/binutils-gdb/gas/testsuite/gas/elf/pr21661.s`
Purpose: regression around `.symver` applied to common symbols `foo` and `bar`. It checks that versioned aliases interact correctly with later `.comm` declarations. Study note: symbol-versioning plus common allocation is the interesting mix.

## `sources/binutils-gdb/gas/testsuite/gas/elf/pr25917.s`
Purpose: tiny regression file with `.dc.l 0x30` and `.dc.l 0x5` in `.debug_info`, likely for parsing/counting 32-bit constants in debug sections. Integration role: crash/format regression rather than semantic depth.

## `sources/binutils-gdb/gas/testsuite/gas/elf/pr27228.s`
Purpose: `.reloc` directive regression using `BFD_RELOC_NONE` against symbol `.LTHUNK5.lto_priv.0` at label `1:`. Integration role: explicit relocation directive handling with private/LTO-style symbol names.

## `sources/binutils-gdb/gas/testsuite/gas/elf/pr27355.s`
Purpose: malformed `.file` syntax regression with `<"input_test.c"` and `.string` use inside `.file`. Integration role: parser error recovery/diagnostics. Study note: “not reached” line suggests the parser should fail before later tokens.

## `sources/binutils-gdb/gas/testsuite/gas/elf/pseudo.s`
Purpose: pseudo-op argument/error coverage for visibility and type directives (`.hidden`, `.internal`, `.protected`, `.local`, `.symver`, `.weak`, `.type`) with missing operands and whitespace-only lines. Integration role: directive parser robustness.

## `sources/binutils-gdb/gas/testsuite/gas/elf/redef.s`
Purpose: repeated `.set sym, ...` redefinition test alternating between local label, constants, and external symbol `xtrn`, with `.long sym` emitted after each change. Integration role: symbol rebinding semantics in emitted relocations/constants.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section-symbol-redef-2.s`
Purpose: regression for section-symbol redefinition involving `.sect x`, symbol rebinding (`x=0`, then `x=u`), `.reloc`, and `y=x`. Integration role: interactions between user symbols and section symbols.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section-symbol-redef.s`
Purpose: simpler section-symbol redefinition test where symbol `x` is first equated to `u`, referenced with `.dc.a x`, then a section named `x` is opened and referenced again. Study note: parser/symbol table must distinguish section name from prior symbol.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section0.s`
Purpose: nested `.section`/`.pushsection`/`.popsection`/`.previous` ordering test across sections `A`, `B`, `C`, and `.data`. Integration role: current/prior section stack correctness.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section1.s`
Purpose: more complex `.previous` stack exercise with multiple returns inside and outside nested pushed sections. Study note: this one tests not just push/pop but the “previous section” chain at each nesting level.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section10.s`
Purpose: ELF extended `.section` syntax test using numeric flags, numeric types, mixed alpha/numeric flags, and `.pushsection` with subsection index. Integration role: parser support for raw flag/type bitmasks.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section11.s`
Purpose: alignment and skip behavior across standard `.bss`, `.data`, and `.text` sections. Integration role: default section properties and alignment semantics. Study note: tiny but touches all three canonical sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section12.s`
Purpose: memory-binding (`d`) section-flag coverage across data/text/bss/grouped sections, including explicit bind values like `0x3`. Integration role: newer ELF section flag parsing plus group/mbind interaction.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section13.s`
Purpose: invalid combination test for `.section .mbind.data,"dw",%nobits` with a `.byte` in a NOBITS context. Integration role: section-type/contents semantic checking.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section14.s`
Purpose: positive `%object` metadata on `.init_array`, `.preinit_array`, and `.fini_array` entries containing relocations to `foo`. Integration role: special section type/size handling for constructor arrays.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section15.s`
Purpose: `unique` section index syntax coverage across `.section` and `.pushsection`, including grouped executable sections and 32-bit max unique IDs. Integration role: parsing/order of unique-section arguments.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section16.s`
Purpose: combined memory-binding plus `unique` syntax coverage on many section kinds and group combinations. Integration role: parser handling of extended argument lists with both bind and unique values.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section17.s`
Purpose: negative/edge test for malformed `unique` usage with oversized or misplaced arguments (`0x100000000`, extra `foo`). Integration role: argument validation for section uniqueness.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section18.s`
Purpose: `__patchable_function_entries` linkage test where section link info references enclosing function symbol (`foo`/`bar`) and stores pointers to patch locations `.LPFE1/.LPFE2`. Integration role: section `sh_link` semantics for patchable-function metadata.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section19.s`
Purpose: unique-section variant of the patchable-function-entry test, mixing function code in `.text` unique sections with metadata in `__patchable_function_entries` unique sections. Study note: ensures uniqueness and link associations coexist.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section2.s`
Purpose: minimal `.section AAA` plus `.global AAA` test where section and symbol share a name. Integration role: symbol/section namespace interactions.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section20.s`
Purpose: grouped COMDAT variant of patchable-function-entry sections, including a unique grouped metadata section for `bar`. Integration role: combined COMDAT, link, and unique-argument behavior.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section21.s`
Purpose: patchable-function-entry section test where metadata for `bar`/`foo` is emitted before the code definitions, and `.dc.a foo` later references a function symbol. Integration role: forward linking from metadata sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section22.s`
Purpose: retain-flag (`R`) section coverage across discardable and retained text/data/bss custom sections with object/function symbols. Integration role: ELF `SHF_GNU_RETAIN` emission and coexistence with ordinary sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section23.s`
Purpose: numeric-flag retain variant using `.section .data.retain_var,"0x200003"` and a normal `_start` function. Integration role: retain flag through raw numeric flag syntax.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section24.s`
Purpose: test that the `R` retain flag can be added to existing standard sections and is preserved across later switches back to those sections. Integration role: sticky section-attribute semantics.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section25.s`
Purpose: `.noinit` section classification coverage, including `.noinit.foo` and `.gnu.linkonce.n.bar`. Integration role: special section-name recognition for noninitialized storage.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section26.s`
Purpose: `.persistent` special-section recognition coverage, including `.persistent.foo`, `.persistent.bss`, and `.gnu.linkonce.p.bar`. Study note: mirrors `.noinit` tests for persistence semantics.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section27.s`
Purpose: standard-section variant of retain-flag coverage, applying `"awR"`/`"axR"` directly to `.bss`, `.data`, and `.text`. Integration role: retain semantics on canonical section names rather than custom section names.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section28.s`
Purpose: retain-flag behavior on note sections (`.note.Linux`, `.note.foo`) with and without explicit `"aR"`/`"R"` flags. Integration role: retain flag on note-type sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section29.s`
Purpose: mergeable string section with retain flag: `.rodata.str1.1,"aMS"` followed by `.rodata.str1.1,"aMSR"`. Integration role: coexistence of merge/string semantics with retain semantics.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section3.s`
Purpose: section-type syntax test using a quoted `"note"` type string in `.section .foo,"","note"`. Integration role: accepted alternate type syntax for note sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section30.s`
Purpose: macro-driven `%S` section-name inheritance test for code/data objects, including plus/minus/`o`/`G` section modifiers, mergeable strings, grouped sections, and NOBITS pushsections. Macros `func`, `data`, and `end` abstract symbol creation and section nesting. Study note: this is a dense parser/section-stack regression file.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section4.s`
Purpose: relocation from `.data` to labels spanning `.text` with a grouped text section reopened later. Expression `.L3 - .L1` is emitted in `.data`. Integration role: section-relative expression handling across ordinary and grouped text sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section5.s`
Purpose: section redefinition/flag mutation test across `.test0`..`.test4`, including incompatible transitions between PROGBITS/NOBITS and flag changes on `.data`/`.bss`. Integration role: diagnostics for reusing section names with changed attributes.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section6.s`
Purpose: subsection behavior test with `.section sec1`, `.subsection 2`, `.pushsection sec2,1`, and nested subsection resets. Integration role: subsection numbering and current-section restoration.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section7.s`
Purpose: `.pushsection` syntax matrix across named sections, subsection numbers, explicit `%progbits`, and grouped `.text`. Integration role: push/pop restoration and argument parsing.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section8.s`
Purpose: invalid/odd flag-letter test with `.section .foo1,"e", %progbits`. Integration role: diagnostics or special handling of unsupported ELF flag letters.

## `sources/binutils-gdb/gas/testsuite/gas/elf/section9.s`
Purpose: special-name section handling for `.gnu.lto_*` and `.gnu_object_only`. Integration role: section classification/renaming behavior for LTO/object-only sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/sh-link-abs.s`
Purpose: `sh_link`/link-symbol regression where `__patchable_function_entries` links to `foo`, but `foo` is later `.set` to absolute `0x1000`. Integration role: section-link target resolution when a symbol stops being section-relative.

## `sources/binutils-gdb/gas/testsuite/gas/elf/sh-link-common.s`
Purpose: same patchable-function-entry link pattern, but `foo` is later declared `.comm foo,8`. Integration role: `sh_link` resolution to common symbols.

## `sources/binutils-gdb/gas/testsuite/gas/elf/sh-link-large-common.s`
Purpose: large common-symbol variant using `.largecomm foo,30,8`. Study note: checks that special common classes still interact sanely with section-link metadata.

## `sources/binutils-gdb/gas/testsuite/gas/elf/sh-link-zero.s`
Purpose: section-link behavior when one metadata section uses link symbol `0`, another uses future section `foo`, and a GC root points at `.LC1`. Integration role: section-link field encoding for zero/null vs named linked sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/size.s`
Purpose: `.size` semantics with symbols defined before/after labels and via `.set` aliases (`bar1`..`bar7`). It tests size assignment before definition and after alias rebinding. Integration role: symbol-size attachment rules.

## `sources/binutils-gdb/gas/testsuite/gas/elf/startof.s`
Purpose: builtin `.startof.(section)` and `.sizeof.(section)` expression coverage, including case variants `.Text`/`.TEXT`. Integration role: assembler-provided section-boundary pseudo-symbol evaluation.

## `sources/binutils-gdb/gas/testsuite/gas/elf/string.s`
Purpose: extended string-section syntax coverage for mergeable string sections in multiple accepted forms (`"S"`, `"S",1`, `"S",%progbits`, etc.). It also includes the older GCC probe style using `@progbits`. Study note: entity size on string sections is explicitly the regression theme.

## `sources/binutils-gdb/gas/testsuite/gas/elf/strtab.s`
Purpose: string-table growth/order fixture using a chain of globals `x`..`xxxxxx`. Integration role: symbol table/string table emission baseline. Risk: intentionally no semantic edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/elf/struct.s`
Purpose: `.struct` layout interaction with real sections: after `l1`, it enters `.struct 2`, defines `w1..w3`, then returns with `.previous` to emit `l2`. Integration role: synthetic-structure offsets versus section location state.

## `sources/binutils-gdb/gas/testsuite/gas/elf/syms.s`
Purpose: unusual-character section/symbol/string test with bytes `\xa5\xc2` embedded in names. Integration role: symbol/section name encoding and `.string8` acceptance. Study note: parser must preserve raw bytes.

## `sources/binutils-gdb/gas/testsuite/gas/elf/symtab.s`
Purpose: simple symbol-table expression mutation test where `shift` is set to 32 then redefined as `shift - 1`. Integration role: self-referential `.set` evaluation and final symbol value emission.

## `sources/binutils-gdb/gas/testsuite/gas/elf/symver.s`
Purpose: positive `.symver` on an object symbol `x`, emitted after defining `%object` type and size. Integration role: versioned symbol alias emission.

## `sources/binutils-gdb/gas/testsuite/gas/elf/text-prev.s`
Purpose: `.previous` behavior when switching from `.data` through a custom alloc section into `.text`, then back. The final `.byte 0` should land in the prior `.aux` section. Integration role: prior-section restoration with text sections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/text-subsect.s`
Purpose: `.text` subsection ordering/alignment test using subsections 0,2,1. Integration role: placement order and padding within executable subsections.

## `sources/binutils-gdb/gas/testsuite/gas/elf/type-2.s`
Purpose: repeated `.type` reassignment semantics across `%function`, `%object`, `%tls_object`, `%gnu_indirect_function`, and `%notype` before symbol definition. Integration role: final symbol type precedence rules.

## `sources/binutils-gdb/gas/testsuite/gas/elf/type-noifunc.s`
Purpose: positive type coverage without IFUNC support expectations, including `%function`, `%object`, `%tls_object`, `%notype`, and `STT_COMMON`. Integration role: baseline type directive handling on targets without IFUNC.

## `sources/binutils-gdb/gas/testsuite/gas/elf/type.s`
Purpose: fuller type coverage including `%gnu_indirect_function` and `%gnu_unique_object`, plus a common symbol tagged `STT_COMMON`. Integration role: ELF symbol type emission across ordinary, TLS, IFUNC, and GNU-unique classes.

## `sources/binutils-gdb/gas/testsuite/gas/elf/visibility.s`
Purpose: visibility/weakness interaction matrix across `.global`, `.weak`, `%gnu_unique_object`, `.internal`, `.hidden`, and `.protected`, with emitted symbols and one relocation to `we`. Integration role: final ELF symbol visibility resolution when multiple directives stack.

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/addr-syntax.s`
Purpose: Epiphany address-syntax smoke test for negative displacements, postmodified immediates with positive/negative offsets, and zero displacement defaults on `ldr/strd/ldrd`. Integration role: parser acceptance for bracketed addressing forms. Study note: all cases are intentionally small and direct.
