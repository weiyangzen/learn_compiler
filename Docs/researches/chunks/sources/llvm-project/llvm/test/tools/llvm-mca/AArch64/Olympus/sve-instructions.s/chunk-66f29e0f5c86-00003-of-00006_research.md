## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/sve-instructions.s`

This chunk is a partial view of an LLVM `llvm-mca` regression test for AArch64 Olympus SVE instruction modeling. The visible content is almost entirely `# CHECK-NEXT:` expectations: each line pins the next row of `llvm-mca` resource-pressure-style output for one SVE instruction spelling.

Important symbols and configuration visible here:
- `CHECK-NEXT` enforces exact sequential output matching through FileCheck.
- Instructions covered include SVE scalar/vector count ops (`dech`, `decw`, `incb`, `incd`, `inch`, `incp`, `incw`), predicate/vector logic (`eor`, `eors`, `eor3`, `eorbt`, `eortb`, `not`, `nots`), FP arithmetic/comparison/conversion/reduction (`fadd`, `fadda`, `fcmeq`, `fcvt`, `fdiv`, `fmla`, `fmin`, `fmax`, `fsqrt`, etc.), sequence/index/insert ops (`index`, `insr`, `lasta`, `lastb`), and many SVE load forms (`ld1*`, `ldff1*`, `ldnf1*`, `ldnt1*`, `ld2*`, `ld3*`, `ld4*`).
- Registers and operands exercise edge cases: `z0`/`z31`, `p0`/`p15`, `x0`/`xzr`, `wzr`, `sp`, immediate boundaries, vector indexed operands, predication modes `/m` and `/z`, `sxtw`/`uxtw`, `lsl`, and `mul vl`.
- Numeric columns such as `0.13`, `0.17`, `0.25`, `0.50`, `1.00`, `1.33`, `2.00`, `4.00`, and `5.00` are expected resource pressures for Olympus execution resources.

Dependencies are the LLVM test stack around `llvm-mca`, FileCheck, AArch64/SVE assembly parsing, and the Olympus scheduling/resource model. The chunk depends heavily on the exact textual layout of `llvm-mca` output.

Integration role: this acts as a broad regression fixture ensuring SVE instruction variants map to stable resource usage in the Olympus model. It also incidentally exercises assembler syntax coverage for many addressing, predication, immediate, lane, and register forms.

Risks and maintenance notes:
- Very brittle to formatting changes in `llvm-mca` output or resource column ordering.
- Any legitimate scheduling-model update will require many numeric expectation changes.
- Because the visible chunk lacks the file header/RUN lines, the exact command and resource-column labels are not visible here.
- The test is large and repetitive, so generated-update errors or copy/paste drift are plausible.

Study notes: read each row as “instruction spelling plus expected resource pressure.” The most useful patterns are differences between simple scalar/vector arithmetic rows, expensive FP divide/sqrt rows, conversion rows with element-width-dependent pressure, and load rows where addressing mode changes add extra resource usage.
