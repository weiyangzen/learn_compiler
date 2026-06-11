## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-sve-instructions.s`

This chunk is part of an LLVM `llvm-mca` regression test for AArch64 SVE instructions on the Cortex C1Premium scheduling model. The visible content is almost entirely `FileCheck` expectations, not executable logic: it locks down the reported instruction metrics and resource-pressure tables emitted by `llvm-mca`.

Important visible mechanisms:

- `# CHECK-NEXT:` lines assert exact sequential output for many SVE instructions.
- The checked instruction metrics include visible columns for per-instruction counts such as `1`, latency-like values such as `2`, `4`, `7`, and reciprocal-throughput-like values such as `0.50`, `1.00`, `2.00`, `8.00`, `10.00`.
- Some instructions include flags in the checked output, e.g. `wrffr p0.b` shows `* U`, so the test also verifies side-effect/unsupported-or-unmodelled style markers in `llvm-mca` output.
- The chunk covers many instruction families: saturating arithmetic and shifts (`uqinc*`, `uqshl`, `uqsub`, `uqrshr*`), predicate operations (`whilege`, `whilerw`, `whilewr`, `brk*`, `cmp*`), crypto/bit operations (`aes*`, `bcax`, `bdep`, `bext`, `bgrp`, `eor3`), floating-point SVE operations (`fadd`, `fdiv`, `fsqrt`, `fmla`, `fcvt*`, `frint*`), SVE length/count/indexing operations (`cnt*`, `inc*`, `dec*`, `index`), and predicated/gather/scalar SVE loads (`ld1*`, `ld1r*`).
- The resource table defines Cortex C1Premium resource names checked by index: `C1PUnitB`, `C1PUnitCME`, `C1PUnitD`, `C1PUnitFlg`, `C1PUnitL23`, `C1PUnitLS0`, `C1PUnitLS1`, `C1PUnitM0`, `C1PUnitM1`, `C1PUnitS0` through `C1PUnitS5`, and `C1PUnitV0/V1`.
- The visible aggregate resource pressure per iteration heavily exercises vector units: `C1PUnitV0` at `1704.00` and `C1PUnitV1` at `1412.00`, with substantial memory/math pressure on `LS0/LS1`, `M0/M1`, and `L23`.

Dependencies and integration role:

- Depends on LLVM’s lit/FileCheck testing flow, `llvm-mca`, the AArch64 parser/printer, and the Cortex C1Premium scheduling/resource model.
- The test acts as a broad compatibility contract between SVE instruction definitions and the machine model used by `llvm-mca`.
- Because the expected output includes full resource-pressure formatting, it validates both scheduling data and stable textual reporting.

Risks:

- Very brittle to formatting changes in `llvm-mca` tables, resource renaming, column alignment, or instruction printer canonicalization.
- Any legitimate scheduling-model update for Cortex C1Premium can require large mechanical updates across this file.
- The huge instruction matrix makes local failures noisy; a single resource mapping change can produce many `CHECK-NEXT` mismatches.
- Since this is a partial chunk, the visible file setup, `RUN:` lines, target features, and actual assembly input are not available here.

Study notes:

- Read the resource-pressure sections as the main ABI/tooling-relevant signal: they show which modeled execution units each instruction consumes.
- Scalar SVE count/inc/dec forms distribute pressure across `M0/M1` and `S*` units with fractional entries, while vector arithmetic mostly hits `V0/V1`.
- Predicated compares and predicate logical operations visibly use predicate/scalar-style resources rather than only vector units.
- Loads show `L23` and `LS0/LS1` pressure, with indexed/gather forms additionally using vector resources.
