## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512.s`

This chunk is part of an LLVM MCA regression test for X86 Sapphire Rapids AVX-512 resource usage. The visible content is dominated by `# CHECK-NEXT:` FileCheck expectations, matching llvm-mca’s per-instruction resource pressure table for AVX-512 instructions.

Important visible instruction groups include:

- Shuffle/unpack: `vshufi64x2`, `vunpckhpd`, `vunpckhps`, `vunpcklpd`, `vunpcklps`
- Square root: `vsqrtpd`, `vsqrtps`, `vsqrtsd`, `vsqrtss`
- Integer subtract: `vpsubd`, `vpsubq`
- Predicate/test mask-producing ops: `vptestmd`, `vptestmq`, `vptestnmd`, `vptestnmq`
- Floating subtract/compare: `vsubpd`, `vsubps`, `vucomiss`

The table values encode expected Sapphire Rapids scheduler/resource-port pressure. Register-only vector forms generally show compute resource use only, while memory forms add load-side pressure such as repeated `0.33` entries. Broadcast memory operands are explicitly tested with AVX-512 forms like `(%rax){1to8}` and `(%rax){1to16}`.

The chunk also verifies AVX-512 masking variants:

- unmasked forms
- merging-mask forms such as `{%k1}` or `{%k3}`
- zeroing-mask forms such as `{%k1} {z}`

For the visible instructions, masking generally does not change expected resource pressure compared with the equivalent unmasked register or memory form.

Dependencies are LLVM’s lit/FileCheck test infrastructure, llvm-mca output formatting, and the X86 Sapphire Rapids scheduling model. The test relies on exact textual alignment and numeric resource values, so even small model or formatting changes can require updates.

Integration role: this file protects LLVM’s Sapphire Rapids AVX-512 scheduling/resource model from accidental regressions. It is especially relevant to backend scheduling data, llvm-mca reporting, and instruction variant coverage for EVEX encodings.

Risks and maintenance notes:

- The expectations are brittle by design: resource-name/order changes or formatting changes can break many `CHECK-NEXT` lines.
- Repeated instruction variants make copy/paste errors plausible, especially around broadcast widths `{1to8}` vs `{1to16}`.
- A scheduling-model correction may legitimately require broad updates here; failures are not necessarily codegen bugs.
- Since this is a partial chunk, the run lines, resource header, and actual assembly input preceding these checks are not visible and should be inspected before changing the test.
