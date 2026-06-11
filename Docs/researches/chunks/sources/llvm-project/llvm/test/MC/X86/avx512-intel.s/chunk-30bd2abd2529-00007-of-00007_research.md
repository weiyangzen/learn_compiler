## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`

**Purpose:** Partial LLVM MC regression test for AVX-512 Intel-syntax X86 assembly encoding. The visible chunk pairs Intel assembly inputs with `// CHECK:` expectations for normalized disassembly text and exact encoded byte sequences.

**Important coverage:**
- `vpermi2q`, `vpermi2ps`, `vpermi2pd` with:
  - high ZMM registers,
  - opmask forms like `{k2}`, `{k5}`,
  - zeroing forms `{z}`,
  - register and memory operands,
  - broadcast memory operands `{1to8}` / `{1to16}`.
- Gather instructions:
  - `vgatherdpd`, `vgatherdps`, `vgatherqpd`, `vgatherqps`
  - `vpgatherdd`, `vpgatherdq`, `vpgatherqd`, `vpgatherqq`
- Scatter instructions:
  - `vpscatterdd`, `vpscatterdq`, `vpscatterqd`, `vpscatterqq`
  - `vscatterdpd`, `vscatterdps`, `vscatterqpd`, `vscatterqps`
- Addressing forms using base + vector index + scale + displacement, including high registers such as `r14`, `r9`, `zmm16+`, `ymm24+`.
- Boundary displacement cases validating compressed EVEX displacement behavior, e.g. `8128` vs `8192`, `-8192` vs `-8256`, and broadcast-scaled limits like `508`/`512`, `1016`/`1024`.

**Dependencies and integration role:** This is test data for LLVM’s MC layer. The visible `CHECK` directives imply FileCheck-style validation of assembler output. It exercises X86 Intel syntax parsing, AVX-512 EVEX prefix generation, opmask encoding, broadcast encoding, register extension bits, SIB addressing with vector indexes, and displacement-size selection.

**Risks / fragility:**
- Exact byte checks are intentionally brittle: any encoding or printer change will fail the test.
- Many cases are mechanically similar, so copy/paste mistakes are possible.
- Several scatter cases appear duplicated with identical input and expected encoding; this may be deliberate coverage from generation, but it increases maintenance noise.
- The chunk begins mid-case, so the first visible `vpermi2d` expectation is incomplete in this partial view.

**Study notes:** This chunk is useful for learning how LLVM validates AVX-512 EVEX encodings: compare the EVEX prefix bytes as masks, zeroing, high registers, broadcasts, and displacement compression change. The gather/scatter cases are especially relevant for understanding vector-index memory operands in Intel syntax.
