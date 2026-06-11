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
