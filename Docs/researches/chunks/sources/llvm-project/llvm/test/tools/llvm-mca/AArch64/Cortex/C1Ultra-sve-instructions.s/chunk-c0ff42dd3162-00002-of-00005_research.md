## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-sve-instructions.s`

This chunk is a large `llvm-mca` regression test for AArch64 SVE on the `C1Ultra` Cortex model. It is not executable program logic; it is a declarative assembly corpus plus `FileCheck` expectations that lock down per-instruction latency, reciprocal throughput, and backend resource usage. The visible span covers a broad swath of SVE/SME-style instruction families: saturating integer ops (`uq*`, `us*`), predicate manipulation (`while*`, `brk*`, `cmp*`), vector permutes (`zip*`, `uzp*`, `ext`, `insr`), crypto/bitmanip (`aes*`, `bcax`, `bdep`, `bext`, `bgrp`), count/index/inc/dec instructions (`cnt*`, `inc*`, `dec*`, `index`), floating-point/complex arithmetic (`fadd`, `fcmla`, `fdiv`, `fsqrt`, `frecpe`, `frint*`), and vector loads (`ld1b`, `ld1d`).

Important visible structure:
- `# CHECK-NEXT:` lines encode the expected `llvm-mca` textual report for each instruction variant.
- The `Resources:` block names the machine-model units (`C1UUnitB`, `C1UUnitL23`, `C1UUnitV0`..`V5`, etc.), which are ABI/tooling-relevant because scheduler model names must match exactly.
- `Resource pressure per iteration` and `Resource pressure by instruction` validate aggregate and per-op dispatch pressure, not just latency.
- Special markers like `* U` on `wrffr` show the test also checks nonstandard `llvm-mca` flags/hazards in the report output.
- The test intentionally exercises many operand forms: immediate vs register, predicated vs unpredicated, scalar-result vs vector-result, indexed lanes, sign/zero-extended addressing, `mul vl` addressing, and edge immediates like `#255`, `#65280`, `#-1`, `#31`.

Dependencies and integration role:
- Depends on LLVM’s AArch64 assembler accepting all shown mnemonics and operand forms.
- Depends on `llvm-mca` report formatting staying stable enough for `FileCheck`.
- Depends on the `C1Ultra` scheduling/resource model definitions elsewhere in LLVM; this file is one of the consumer-side validation points for that model.
- Integrates with LLVM’s `lit` test suite for `llvm-mca`, acting as a regression barrier when instruction scheduling tables or report formatting change.

Risks and maintenance concerns:
- Extremely brittle to intentional scheduler tuning: even small latency/throughput/resource-model changes will cascade through many `CHECK-NEXT` lines.
- The test is format-coupled as well as model-coupled; benign output layout/name changes can fail it.
- Because coverage is very broad in one file, failures may be hard to isolate to a single instruction family.
- As a chunked partial view, visible expectations rely on unseen setup/run lines and likely surrounding instruction ordering, so local edits require awareness of whole-file report sequencing.

Study notes:
- Integer vector ALU ops in this span often show `1` cycle latency with `0.17` reciprocal throughput, suggesting wide distribution across six vector units (`V0`..`V5`) in the model.
- Predicate/scalar count/index/inc/dec instructions often consume the scalar/control-style resources (`S*`/predicate-related rows) rather than vector rows.
- Expensive FP ops stand out clearly here: `fdiv`/`fsqrt` have much larger modeled costs than `fadd`/`fmul`, which is useful when learning how `llvm-mca` exposes backend asymmetry.
- Load forms at the end validate both base+scalar and gather-like vector-indexed addressing, so this file is also checking addressing-mode scheduling, not just opcode scheduling.
