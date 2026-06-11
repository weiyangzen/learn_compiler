## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512.s`

**Purpose:** Partial view of an LLVM `llvm-mca` regression test for X86 Znver4 AVX-512 resource-pressure modeling. The visible content is almost entirely `# CHECK-NEXT:` lines that validate per-instruction resource usage output for many AVX-512 instructions and addressing/masking variants.

**Important symbols/configuration:** The checked instructions include AVX-512 conversion/move forms (`vpmov*`, `vpmovsx*`, `vpmovzx*`), integer arithmetic/shuffle/permutation forms (`vpmulld`, `vpsubd`, `vpsubq`, `vpermd`, `vperm*`, `vpshufd`, `vpunpck*`), scatter forms (`vpscatter*`, `vscatter*`), vector tests producing mask registers (`vptest*`), floating-point arithmetic/sqrt forms (`vsubpd`, `vsubps`, `vsqrt*`), comparisons (`vucomiss`), and unpack/shuffle forms (`vunpck*`, `vshuf*`). Variants cover register operands, memory operands, broadcast memory operands like `(%rax){1to16}` / `{1to8}`, mask operands such as `{%k1}` / `{%k3}`, and zeroing `{z}`.

**Dependencies:** This file depends on LLVM’s lit/FileCheck test flow and on `llvm-mca` producing a stable resource-pressure table for the Znver4 scheduling model. The numeric columns are expected resource pressure values; the exact resource names/header are outside this chunk.

**Integration role:** The test acts as a golden-output guard for Znver4 AVX-512 scheduling/resource definitions. If backend scheduling models, instruction itineraries, resource naming/order, or `llvm-mca` formatting changes, these `CHECK-NEXT` rows will detect differences.

**Risks:** The test is brittle by design: column order, spacing, and exact floating-point pressure values must match. Because this chunk starts mid-file, the command lines, target CPU flags, and table header are not visible. There are repeated `vpsubd`/`vpsubq` blocks in the visible chunk, but without the full file it is not possible to tell whether that duplication is intentional coverage or generated redundancy.

**Study notes:** Treat each row as an ABI-like contract between X86 scheduling data and `llvm-mca` output. Memory forms consistently add load/resource pressure columns compared with pure register forms, broadcast forms are checked separately, and masked/zeroing forms often share the same pressure as their unmasked register or memory counterpart except for some mask-producing/test cases such as `vptest*` with `{%k3}`.
