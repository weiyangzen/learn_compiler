## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512.s`

Partial chunk of an LLVM `llvm-mca` test for X86 Ice Lake Server AVX-512 resource pressure reporting.

**Purpose:**  
This section validates expected per-instruction execution resource usage for AVX-512 instructions. The visible lines are mostly `# CHECK-NEXT:` FileCheck expectations, matching `llvm-mca` output rows for specific instructions and operands.

**Important symbols/configuration:**

- `# CHECK-NEXT:` anchors exact sequential output expectations.
- Instructions covered here include:
  - Integer subtract: `vpsubd`, `vpsubq`
  - Mask/test ops: `vptestmd`, `vptestmq`, `vptestnmd`, `vptestnmq`
  - Floating subtract/compare: `vsubpd`, `vsubps`, `vucomiss`
  - Unpack/shuffle ops: `vunpckhpd`, `vunpckhps`, `vunpcklpd`, `vunpcklps`
- Operand variants include:
  - Register operands, e.g. `%zmm16, %zmm17, %zmm19`
  - Memory operands, e.g. `(%rax)`
  - Broadcast memory forms, e.g. `(%rax){1to16}`, `(%rax){1to8}`
  - Masked forms, e.g. `{%k1}`, `{%k3}`
  - Zeroing masked forms, e.g. `{%k1} {z}`

**Dependencies/integration role:**  
This file depends on LLVM’s lit/FileCheck test infrastructure and the `llvm-mca` X86 scheduling model for Ice Lake Server. The numeric columns are expected resource-pressure values emitted by `llvm-mca`; the test guards against changes in instruction scheduling/resource modeling.

**Risks:**  

- The chunk starts mid-line with `ubd (%rax), %zmm17, %zmm19 {%k1} {z}`, so the actual assembly input immediately before the first visible check is truncated.
- These checks are brittle by design: any legitimate scheduling model update, formatting change, or resource renaming/order change in `llvm-mca` can require mass updates.
- Memory and broadcast variants have distinct expected resource usage; mistakes here could hide incorrect load-port or execution-port modeling.

**Study notes:**  

- Register-only `vsubpd`/`vsubps` use a single visible execution resource column with `1.00`; memory forms add `0.50 0.50` load-resource pressure.
- `vptest*` register forms show `1.00` on a later execution resource column; memory/broadcast forms add `0.50 0.50`.
- `vunpck*` register forms similarly use one shuffle/execution resource column, while memory and broadcast forms add load resource pressure.
- Masking and zeroing generally preserve the same visible resource profile as the corresponding unmasked form in this chunk.
