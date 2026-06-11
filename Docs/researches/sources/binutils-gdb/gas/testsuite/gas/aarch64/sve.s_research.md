# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s/chunk-1a63ade1e883-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s/chunk-1a63ade1e883-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s/chunk-1a63ade1e883-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s/chunk-1a63ade1e883-00004-of-00005_research.md` |
| 5 | 1048576-1284937 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s/chunk-1a63ade1e883-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-1a63ade1e883-00001-of-00005`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s`

This chunk is a large AArch64 SVE assembler acceptance test. It enumerates valid instruction spellings and operand forms so `gas` can parse, classify, and encode SVE mnemonics across many register classes, element widths, predicates, immediates, and addressing modes. The file is test data, not runtime logic.

Important visible symbols and syntax patterns:
- The opening `.equ` directives redefine names like `z0`, `z0.b`, `p0`, `b0`, `w0`, `x0` as symbols, which appears intended to verify that the assembler still recognizes architectural register tokens correctly even when similarly named symbols exist.
- Nearly every instruction is emitted in lowercase and uppercase, showing explicit case-insensitivity coverage for mnemonics, registers, qualifiers, and immediates.
- The chunk exercises many SVE forms: scalar-to-vector moves/copies (`mov`, `cpy`, `dup`, `dupm`), predicate ops (`movs`, `not`, `ands`, `bics`, `brk*`), integer/vector arithmetic and logic (`abs`, `add`, `and`, `bic`, `eor`, `asr`, `asrd`, `asrr`), reductions (`andv`, `eorv`, `faddv`), lane and structure ops (`ext`, `compact`), count/decrement family (`cntb/cnth/cntw/cntd/cntp`, `decb/dech/decw/decd/decp`), comparison family (`cmpeq/cmpge/cmpgt/cmphi/cmphs/cmple/cmplo/cmpls/cmplt/cmpne`), and floating/complex ops (`fmov`, `fabs`, `fabd`, `fadd`, `fadda`, `fcadd`, `fcmla`, `facge`, `facgt`).
- It stresses operand qualifiers and element widths extensively: `.b/.h/.s/.d/.q`, predicate modes `/m` and `/z`, lane syntax like `z0.b[63]`, scalar register sources (`b/h/s/d`, `w/x`, `sp/wsp`), and vector-address forms such as `adr z0.d, [z0.d,z0.d,sxtw #3]`.
- Immediate coverage is broad and boundary-oriented: signed byte/halfword/word/dword ranges, shifted immediates, floating literals in multiple textual formats, and SVE vector-length selectors like `pow2`, `vl1`...`vl256`, `mul3`, `mul4`, `all`.

Dependencies and integration role:
- This source depends on the GNU assembler AArch64 frontend/backend understanding SVE register classes, predicate qualifiers, immediate encodings, and opcode aliases.
- Within the `gas` testsuite, this file’s role is to provide a dense corpus of valid SVE assembly syntax for parser/encoder regression coverage. The visible content suggests it is likely paired elsewhere with expected output or diagnostics, but that is not visible in this chunk.

Risks and maintenance concerns:
- The file is highly repetitive and likely generated or mechanically curated; small spec or parser changes can require synchronized updates across many variants.
- Because it mixes many semantic categories in one monolithic source, failures may be hard to localize without companion expected-output files.
- Boundary values are densely tested, so any backend change in accepted immediate ranges, lane bounds, or alias handling is likely to cause broad fallout.

Study notes:
- Read this as a grammar/encoding coverage matrix rather than hand-written algorithmic code.
- The most informative patterns are the systematic operand sweeps: register number extremes (`0/1/31`, predicates `0/2/7/15`), width suffixes, merge/zero predicate modes, and immediate edge values.
- The `.equ` register-name shadowing at the top is an especially useful clue that the test is validating token recognition robustness, not just instruction encodings.
- Since this is only a partial chunk, conclusions should be limited to “valid-form coverage for SVE assembly parsing/encoding” rather than the full file’s total instruction coverage.

### Chunk 2: `chunk-1a63ade1e883-00002-of-00005`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s` (chunk)

**Purpose**  
This chunk is an exhaustive assembler-syntax corpus for AArch64 SVE floating-point, increment, indexing, lane-insert/extract, and load instructions. It is test data rather than executable logic: the file enumerates legal spellings and operand combinations that `gas` should accept and encode.

**Important symbols and configuration**  
Visible instruction families include:
- Floating-point compute and compare: `fcmla`, `fcmeq`, `fcmge`, `fcmgt`, `fcmle`, `fcmlt`, `fcmne`, `fcmuo`, `fdiv`, `fdivr`, `fmad`, `fmla`, `fmls`, `fmsb`, `fmul`, `fmulx`, `fmax`, `fmaxnm`, `fmin`, `fminnm`, `fneg`, `fnmad`, `fnmla`, `fnmls`, `fnmsb`, `frecpe`, `frecps`, `frecpx`, `frsqrte`, `frsqrts`, `fscale`, `fsqrt`, `fsub`, `fsubr`, `ftmad`, `ftsmul`, `ftssel`.
- Floating-point convert/copy/rounding: `fcpy`, `fcvt`, `fcvtzs`, `fcvtzu`, `fdup`, `fexpa`, `frinta`, `frinti`, `frintm`, `frintn`, `frintp`, `frintx`, `frintz`.
- Reductions and predicate-driven forms: `fmaxnmv`, `fmaxv`, `fminnmv`, `fminv`.
- SVE scalar/vector increment and indexing: `incb`, `incd`, `inch`, `incw`, `incp`, `index`, `insr`, `lasta`, `lastb`.
- Large load matrix: `ld1b`, `ld1d`, `ld1h`, `ld1rb`, `ld1rd`, `ld1rh`, `ld1rsb`, `ld1rsh`, `ld1rsw`, `ld1rqb`, `ld1rqd`, `ld1rqh`, `ld1rqw`, `ld1rw`, `ld1sb`, `ld1sh`, `ld1sw`.

Operand-space coverage is the main “configuration” here:
- Vector widths: `.b`, `.h`, `.s`, `.d`.
- Registers: low/high extremes like `z0`, `z31`, `p0`, `p15`, `x0`, `xzr`, `wzr`.
- Predicate modes: `/m`, `/z`, typed predicates like `p0.h`.
- Immediate variants: angles `#0/#90/#180/#270`, FP literals like `#0.0`, `#0.5`, `#1.0`, `#2.0`, negative values, scientific notation spellings.
- Case-insensitivity checks: nearly every lowercase mnemonic is mirrored by uppercase `FCMLA`, `LD1B`, etc.
- Addressing forms: base+vector index, base+scalar index, `uxtw`/`sxtw`, explicit shifts, `mul vl`, vector-base forms like `[z0.s,#0]`, and immediate offsets.
- SVE count keywords for `inc*`: `pow2`, `vl1`..`vl256`, `mul3`, `mul4`, `all`, numeric counts.

**Dependencies**  
The chunk depends on the AArch64 SVE parser/encoder in GNU `gas` understanding:
- Element-typed Z/P registers.
- SVE predicate qualifiers and merge/zero semantics.
- SVE immediate alias rules and accepted floating literal spellings.
- SVE addressing-mode parsing, including scaled vector-index forms and `mul vl`.

No helper macros or local symbols are visible in this chunk; the file is mostly flat instruction lists.

**Integration role**  
This is a backend conformance surface for assembler acceptance and encoding. The chunk stresses:
- Mnemonic aliases and case folding.
- Operand-type validation across element widths.
- Boundary register numbers and lane indices.
- Immediate canonicalization vs alternative literal spellings.
- Rich load-address syntax that is easy for an assembler/parser to mishandle.

Because the chunk is pure test input, its value is breadth: a regression in operand parsing or encoding should break assembly or change emitted bytes elsewhere in the testsuite flow.

**Risks**  
- The file is extremely repetitive, so manual maintenance is error-prone; accidental omissions or duplicated cases are hard to notice.
- This chunk appears to contain only positive coverage. If matching negative tests live elsewhere, they are not visible here.
- Some cases test multiple textual spellings of the same semantic immediate; if downstream verification only checks acceptance, parser bugs could hide behind aliasing.
- The chunk is partial and ends mid-`ld1sw` coverage, so local conclusions about completeness must stay limited.

**Study notes**  
- Treat it as a matrix, not as algorithmic code: mnemonic family × element width × predicate mode × addressing form.
- The repeated uppercase lines are likely there to verify case-insensitive parsing, not to test different semantics.
- `incb/incd/inch/incw/incp/index/insr/lasta/lastb` are useful markers for the non-floating-point transition in the chunk.
- The `ld1*` region is the densest part: it systematically walks scalar-index, vector-index, sign/zero-extended index, vector-base, immediate-offset, and replicate-load forms.

### Chunk 3: `chunk-1a63ade1e883-00003-of-00005`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s` (partial chunk)

This chunk is a dense positive test corpus for GAS’s AArch64 SVE assembler frontend. It enumerates valid spellings and operand combinations rather than implementing runtime logic: the visible content is almost entirely standalone instruction lines covering parsing, operand normalization, and likely encoding coverage for many SVE memory, arithmetic, predicate, and reduction forms.

Important visible coverage areas:
- Memory/load families: `ld1sw`, `ld1w`, structured loads `ld2*`/`ld3*`/`ld4*`, first-fault loads `ldff1*`, non-fault loads `ldnf1*`, non-temporal loads `ldnt1*`, and raw `ldr` into `p*`/`z*`.
- Arithmetic/bit ops: `lsl`, `lsr`, `lslr`, `lsrr`, `mad`, `mla`, `mls`, `msb`, `mul`, `neg`, `not`, `orr`.
- Predicate ops and traversal: `nand`, `nands`, `nor`, `nors`, `orn`, `orns`, `orr`, `orrs`, `pfalse`, `pfirst`, `pnext`.
- Reductions and prefetch: `orv`, `prfb`.

Key operand/configuration patterns visible:
- Repeated lower/upper-case spellings verify case-insensitive parsing.
- Both braced and unbraced vector operands appear for some loads, e.g. `z0.d` vs `{z0.d}`.
- Predication modes are exercised with `/z` and `/m`, mostly using `p0`, `p2`, `p7`, `p15`.
- Addressing modes are heavily stressed: scalar+scalar (`[x0,x0]`), scalar+vector (`[x0,z0.d,...]`), vector-base (`[z0.d,#0]`), immediate+`mul vl`, `lsl`, `uxtw`, `sxtw`, `sp`, and `xzr`.
- Boundary immediates are explicitly sampled, e.g. `#-8`, `#7`, `#255`, `#-256`, shift extremes, and wide ORR immediates like `#0x7fffffff7fffffff`.

Dependencies and integration role:
- This file depends on GAS AArch64+SVE instruction parsing and operand validation; the surrounding testsuite likely assembles this source and compares encodings/disassembly, but that harness is not visible here.
- The chunk acts as regression coverage for assembler acceptance of legal SVE syntax variants and edge-case operand forms, especially around addressing/shift encodings and predicate-controlled operations.

Risks and caveats from the visible slice:
- This is only a positive corpus in the excerpt; invalid-form rejection coverage is not visible.
- The chunk is mechanically repetitive and large, which improves coverage but raises maintenance risk when ISA syntax changes.
- The excerpt starts mid-line and ends mid-instruction family, so local structure, comments, and any organization present elsewhere in the file are not visible.
- Because expected encodings/output files are not shown, this chunk alone confirms intended accepted syntax breadth more than exact binary correctness.

Study notes:
- Read it as a matrix: mnemonic family × element width (`.b/.h/.s/.d`) × predicate mode × addressing mode × immediate edge values.
- The most ABI/tooling-relevant detail is operand-form normalization: GAS is being taught to accept canonical and alternate spellings for the same SVE instruction class.
- Structured loads and first-fault/non-fault/non-temporal loads appear to be major focus areas in this slice, suggesting these are historically error-prone parser/encoder paths.

### Chunk 4: `chunk-1a63ade1e883-00004-of-00005`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s` (chunk)

This chunk is a large positive-coverage assembler test for AArch64 SVE syntax in `gas`. It enumerates many accepted spellings and operand forms rather than implementing logic: the file’s role is to make the assembler accept valid mnemonics, aliases, predicates, element widths, immediates, and addressing modes for SVE instructions.

Visible coverage is especially heavy on:
- Prefetch instructions: `prfb`, `prfd`, `prfh`, `prfw` with cache-policy names (`pldl1keep`, `pstl3strm`, etc.) and numeric prefetch opcodes (`#6`, `#15`).
- Predicate operations: `ptest`, `ptrue`, `ptrues`, `punpkhi`, `punpklo`, `rdffr`, `rdffrs`, `setffr`.
- Data transforms and arithmetic: `rbit`, `rev`, `revb`, `revh`, `revw`, `sabd`, `saddv`, `scvtf`, `sdiv`, `sdivr`, `sdot`, `sel`, `smax/smin`, `smaxv/sminv`, `smulh`, `splice`, `sqadd`, `sqsub`.
- Vector-length-scaled scalar/vector counters: `sqdecb/sqdecd/sqdech/sqdecw`, `sqincb/sqincd/sqinch/sqincw`, `sqdecp/sqincp`.
- Memory stores: `st1b`, `st1d`, `st1h`, `st1w` across many addressing forms.

Important syntax/configuration patterns visible here:
- Case-insensitivity is explicitly tested by pairing lowercase and uppercase spellings.
- Multiple lane suffixes are exercised: `.b`, `.h`, `.s`, `.d` on both predicate and vector operands.
- Predicate register variation is broad but bounded (`p0`, `p2`, `p7`, `p15` appear repeatedly).
- Addressing coverage is systematic:
  - scalar + scalar: `[x0,x4]`, `[x0,x30,lsl #N]`
  - scalar + vector-indexed: `[x0,z0.s,uxtw]`, `[x0,z0.d,sxtw #3]`, `[x0,z0.d,lsl #2]`
  - vector base/index forms: `[z0.s,#0]`, `[z0.d,#120]`
  - VL-scaled immediates: `[x0,#0,mul vl]`, signed edges like `#31`, `#-32`
- Enumerated VL-pattern operands are heavily tested: `pow2`, `vl1` through `vl256`, `mul3`, `mul4`, `all`, plus raw immediates like `#14`..`#28`.
- Some store mnemonics are checked in both compact and brace-wrapped forms, e.g. `st1b z0.b, ...` and `st1b {z0.b}, ...`, implying parser normalization expectations.

Dependencies and integration role:
- This source depends on GAS’s AArch64/SVE parser, operand classifier, and instruction encoder tables; the test is only meaningful in that assembler/testsute context.
- The chunk is effectively an ABI/encoding regression net: if operand parsing, mnemonic alias handling, immediate-range validation, or address-mode matching changes, this file should catch it.
- The structure suggests auto-generated or mechanically expanded coverage, which is common for ISA syntax validation suites.

Risks and maintenance notes:
- Because this is dense enumerative coverage, accidental edits can silently remove important operand combinations without obvious semantic clues.
- The chunk appears almost entirely positive tests; invalid-form coverage likely lives elsewhere, so this file alone cannot prove rejection behavior.
- Repetition increases review difficulty; when changing AArch64 SVE parsing rules, verify the exact affected families rather than spot-checking a few lines.
- The visible chunk is partial, so conclusions should stay limited to syntax coverage patterns, not overall file completeness or surrounding test harness behavior.

Study notes:
- Read this as a grammar/encoding matrix, not as executable algorithmic code.
- Group instructions by operand shape to understand intent faster: prefetch, predicate control, vector arithmetic, VL-count instructions, then memory stores.
- The immediate/value choices highlight boundary testing: small defaults, maximum named patterns, signed VL offsets, and lane-index extremes.
- The repeated upper/lowercase pairs and optional syntax variants are a strong signal that assembler canonicalization behavior is part of the contract being tested.

### Chunk 5: `chunk-1a63ade1e883-00005-of-00005`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s`

This chunk is a data-heavy GNU `gas` conformance test for AArch64 SVE syntax and encoding coverage, not algorithmic program logic. The visible portion enumerates accepted assembly spellings for many SVE instructions, usually in lowercase and uppercase, and often in multiple syntactic aliases (`{z0.s}` vs `z0.s`, register lists vs ranges, explicit `lsl`/`mul vl` vs shorthand). The goal is to stress parser acceptance, operand-class checking, and canonical disassembly/round-trip behavior.

Important visible coverage areas:
- Memory/store forms: `st1w`, `st2{b,d,h,w}`, `st3*`, `st4*`, `stnt1{b,d,h,w}`, `str` for predicates and vectors.
- Integer/vector ops: `sub`, `subr`, `uabd`, `udiv`, `udivr`, `udot`, `uqadd`, `uqsub`, `umax`, `umin`, `umulh`.
- Widen/unpack/extend ops: `sunpkhi/lo`, `uunpkhi/lo`, `sxtb/sxth/sxtw`, `uxtb/uxth/uxtw`.
- Predicate/vector permutations: `tbl`, `trn1/2`, `uzp1/2`, `zip1/2`.
- Predicate generation/control-flow style ops: `whilele/lo/ls/lt`, `wrffr`.
- Saturating scalar/vector count-update families: `uqdec*`, `uqinc*`, `uqdecp`, `uqincp`, with many pattern operands such as `pow2`, `vl1`…`vl256`, `mul3`, `mul4`, `all`, immediate counts, and `mul #N`.
- Compare and FP compare families: `cmple/cmplo/cmpls/cmplt`, `facle/faclt`, `fcmle/fcmlt`.
- Immediate logical forms: `bic`, `eon`, `orn`.
- FP immediate moves: `fmov z*.{h,s,d}, #0.0`, including predicated merge forms.

Dependencies and integration role:
- This file is test input for the AArch64 SVE `gas` testsuite, so it depends on assembler support for SVE mnemonics, operand validation, and disassembly normalization.
- `.include "advsimd-compnum.s"` pulls in extra test content from another source file not shown here.
- The PR-specific tail comment explicitly documents one regression target: verifying `[Rn]` parses equivalently to `[Rn,xzr]` for `ldff1*` forms.

Risks and maintenance notes:
- The chunk is intentionally repetitive and very large, which improves coverage but makes omissions and accidental duplication hard to spot manually.
- Because this is only the `.s` side, expected output files or harness directives are not visible; correctness here is mostly about accepted syntax breadth, not self-describing expected failures.
- The visible tests emphasize legal boundary values (`#-1`, `#-8`, `#255`, `vl256`, various `mul #N`), so future ISA/parser changes could easily break edge-case encodings first.
- Study this as a grammar/encoding corpus: the interesting information is the operand matrix and alias set, especially predicate qualifiers (`/m`, `/z`), lane widths, address forms, and immediate domains.
