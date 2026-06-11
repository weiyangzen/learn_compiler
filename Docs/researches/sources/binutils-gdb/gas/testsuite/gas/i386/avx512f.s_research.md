# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s/chunk-84c5a20bb2ef-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s/chunk-84c5a20bb2ef-00002-of-00003_research.md` |
| 3 | 524288-697549 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s/chunk-84c5a20bb2ef-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-84c5a20bb2ef-00001-of-00003`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s`

Purpose: GAS i386 testsuite input that stress-tests 32-bit AT&T-syntax assembly acceptance and encoding coverage for AVX-512F instructions. The visible chunk is a large operand-matrix file, not executable program logic; `_start` is just an anchor label after `.text`.

Important symbols/configuration:
- `.text` and `_start:` are the only structural symbols visible.
- Comments such as `# AVX512F` and `# AVX512F Disp8` document intended feature class and compressed-displacement boundary cases.
- No visible `.arch`/`.cpu` directives appear in this chunk, so AVX-512F enablement is not configured inside the shown text.
- Operand forms systematically vary:
  - mask/zeroing: `{%k7}`, `{%k7}{z}`
  - rounding / exception control: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, `{sae}`
  - broadcast memory forms: `{1to8}`, `{1to16}`
  - immediates: mostly `$0xab` and `$123`
  - displacement boundary probes: e.g. `8128/8192`, `1016/1024`, `508/512`, and negative mirrors

Dependencies:
- Depends on GNU `gas` i386 parser/encoder understanding AVX-512F register classes (`%zmm`, `%ymm`, `%xmm`, `%k`), AT&T operand order, EVEX masking, broadcast, SAE/rounding decorators, and gather/scatter addressing forms.
- Implicitly depends on external testsuite expectations or driver flags not shown here; this file only provides assembly source.

Integration role:
- Acts as a coverage corpus for the assembler backend, especially EVEX encoding decisions in 32-bit mode.
- The instruction families covered in the visible chunk include floating-point arithmetic, comparisons, moves, converts, FMA/FMSUB/FNMADD/FNMSUB variants, gather/scatter, permutes/shuffles, broadcasts, expands/compresses, bitwise ops, shifts, min/max, and integer comparisons.
- The repeated “normal / masked / masked-zero / memory / broadcast / Disp8 boundary” pattern suggests the file is designed to catch parser or encoder regressions across operand forms rather than validate runtime behavior.

Risks:
- This is highly manual and repetitive, so maintenance risk is omission or inconsistent variant coverage when instructions are added or syntax rules change.
- Comments like `Disp8` are informative only; the actual pass/fail oracle is elsewhere, so mismatches between comment intent and encoded output would not be visible from this file alone.
- Duplicate-looking cases appear in gather/scatter blocks; they may be intentional redundancy, but they also make accidental duplication hard to distinguish from purposeful coverage.
- The chunk is partial and ends mid-instruction (`vpsravq ... -1024(%edx){1to8}, %`), so visible coverage is incomplete.

Study notes:
- The most valuable pattern is the boundary selection: each instruction often tests exactly-on-Disp8-scale and just-outside values to exercise compressed displacement encoding.
- Scalar forms (`sd`/`ss`) are tested separately from packed vector forms, with mask requirements preserved where AVX-512F defines them.
- Named compare mnemonics (`vcmpeq_oqpd`, `vcmptrueps`, etc.) and immediate-form compares (`vcmppd`, `vpcmpd`, `vpcmpq`) are both covered, which is useful for studying GAS mnemonic alias handling.
- Gather/scatter cases are especially relevant for 32-bit mode because they combine legacy addressing bases with AVX-512 index vector registers.

### Chunk 2: `chunk-84c5a20bb2ef-00002-of-00003`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s` (chunk)

**Purpose:** This chunk is an assembler conformance corpus for AVX-512F on x86 in `gas`. It enumerates valid instruction forms rather than implementing logic: vector/scalar ops, compare predicates, mask-register ops, broadcasts, compressed-disp boundary cases, SAE/rounding modifiers, and both AT&T and Intel syntaxes.

**Important symbols/configuration visible here:**
- Syntax modes: the chunk begins in AT&T syntax and later switches with `.intel_syntax noprefix`.
- Register classes heavily exercised: `zmm`, `ymm`, `xmm`, GPRs (`eax`, `ebp`), and opmask regs (`k1`, `k5`, `k6`, `k7`).
- AVX-512 modifiers covered systematically:
  - masking and zeroing: `{%k7}`, `{%k7}{z}`
  - broadcast: `{1to8}`, `{1to16}`, `qword bcst`, `dword bcst`
  - embedded rounding / SAE: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, `{sae}`
- Encoding-boundary probes are explicit via comments like `# AVX512F Disp8` and paired offsets such as `8128/8192`, `1016/1024`, `508/512`, `-8192/-8256`, which are classic compressed-displacement edge cases.
- Instruction families represented include shifts/rotates, unpack/shuffle/permutation ops, reciprocal/sqrt approximations, scatter/compress/expand, integer/fp conversions, compare-predicate aliases, `kmovw`/`kandw`/`kshift*`, and large FMA/FMSUB/FNMADD matrices.

**Dependencies and integration role:**
- This source depends on the GNU assembler i386/x86-64 parser and EVEX encoder understanding AVX-512F operand forms and aliases.
- It also depends on the gas testsuite infrastructure outside this chunk to assemble the file and validate encodings/diagnostics.
- Integration-wise, this is regression coverage for operand parsing and encoding selection, especially where syntax, masking, broadcasts, immediate fields, and disp8 compression interact.

**Risks / things to watch:**
- The chunk is intentionally repetitive, so maintenance risk is silent omission or inconsistency across one operand variant in a family.
- Mid-file syntax switching raises parser-regression value, but also makes local edits easy to get wrong if operand order conventions are mixed.
- Compare mnemonics include both generic forms (`vcmppd`, `vcmpps`) and many predicate aliases (`vcmpeq_oqpd`, `vcmpnlt_uqps`, etc.); alias handling is a likely regression surface.
- This is only a partial view: it starts mid-stream and ends truncated on `vfnmsub132pd ... qword`, so any conclusions should be limited to visible coverage only.

**Study notes:**
- Read this as a matrix generator by hand: for each mnemonic family, the file walks register, masked, zero-masked, memory, broadcast-memory, disp8 edge, and immediate/rounding variants.
- The `Disp8` comments are the highest-signal parts for ABI/binary-tooling study because they target exact EVEX compressed-displacement encoding boundaries.
- The Intel-syntax half mirrors the AT&T half and is useful for spotting parser coverage rather than new semantic coverage.
- No control flow, labels, or callable symbols are visible here; the file’s value is purely as encoding/acceptance test data.

### Chunk 3: `chunk-84c5a20bb2ef-00003-of-00003`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s`

This chunk is a dense assembler acceptance/encoding corpus for AVX-512F in GAS’s i386 testsuite. It is not algorithmic code; it enumerates legal instruction spellings and operand combinations so the assembler can be checked against EVEX-form parsing and encoding rules.

Purpose and visible structure:
- Covers a very broad AVX-512F surface: fused multiply-add/sub variants, gathers/scatters, math ops, moves, permutes/shuffles, compares, integer vector ops, mask-register ops, conversions, compress/expand, insert/extract, and scalar/vector forms.
- Repeats each mnemonic across operand-shape families: register-register, register-memory, memory-store, broadcast memory, immediate-controlled forms, and mask-register forms.
- Comments like `# AVX512F` and `# AVX512F Disp8` label the ISA subset and highlight compressed-displacement boundary cases.

Important symbols/configuration visible in the chunk:
- EVEX mask syntax is exercised heavily: `{k7}`, `{k1}`, and zeroing `{z}`.
- Embedded rounding / SAE modifiers are covered: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, `{sae}`.
- Broadcast operands are tested with `dword bcst` and `qword bcst`.
- Immediate-bearing instructions use both hex and decimal literals (`0xab`, `123`) to validate parser handling.
- Multiple register classes appear: `xmm`, `ymm`, `zmm`, general registers like `eax`/`ebp`, and mask registers `k5`/`k6`/`k7`.
- Memory operands stress many addressing modes: simple `[ecx]`, scaled indexed `[esp+esi*8-123456]`, compressed-disp boundary values like `[edx+8128]` vs `[edx+8192]`, negative boundaries like `[edx-8192]` vs `[edx-8256]`, and even short forms at the end like `[bx]`, `[bx+0x40]`, `[bx+0x1234]`.

Dependencies and integration role:
- Depends on GAS understanding Intel-syntax x86 assembly with AVX-512F extensions enabled.
- Integrates as a testsuite input file for `gas/testsuite/gas/i386`, likely paired elsewhere with expected encodings/disassembly checks, but this chunk itself is only the source stimulus.
- The repeated disp8 threshold cases imply dependency on correct EVEX compressed-displacement scaling by element/vector width.

Risks and edge cases this chunk is targeting:
- Encoding bugs around compressed disp8 cutovers are a primary risk; the file repeatedly tests just-inside / just-outside thresholds.
- Parser bugs around masking, zeroing, broadcast, and embedded rounding combinations are another major target.
- Mixed scalar/vector and memory/register forms can expose operand-type table mistakes.
- Gather/scatter addressing with vector index registers (`ymm7`, `zmm7`) and masked memory ops are high-risk encoder paths.
- The final `vaddps zmm0, zmm0, [bx...]` lines appear to probe non-default address-size handling in 16-bit-style addressing, which is easy to mishandle in x86 assemblers.

Study notes:
- Read this as a coverage matrix, not as hand-written “program” logic.
- The `Disp8` comments are especially valuable: they reveal the exact boundary values the test author expects the encoder to treat differently.
- Instruction families are organized by mnemonic blocks; comparing one block to another shows the common EVEX feature schema GAS must support consistently.
- If researching assembler behavior, this chunk is most useful for understanding operand-form coverage and the kinds of regressions the i386 AVX-512F tests are meant to catch.
