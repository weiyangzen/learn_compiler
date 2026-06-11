## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-sve-instructions.s`

This chunk is part of an `llvm-mca` regression test for AArch64 Neoverse V2 SVE instruction modeling. The visible content is almost entirely `# CHECK-NEXT:` expectations: each line records expected per-resource pressure numbers followed by the assembly instruction whose modeling is being checked.

Important visible mechanisms and symbols:
- `CHECK-NEXT` enforces exact sequential output matching, so instruction order and table formatting are part of the test contract.
- The numeric columns are expected resource pressure or usage values emitted by `llvm-mca`; examples include `0.25`, `0.33`, `0.50`, `1.00`, `2.00`, `4.50`, `9.00`, `11.00`, and `20.00`.
- Covered instruction families include SVE first-faulting/non-faulting/non-temporal loads (`ldff1*`, `ldnf1*`, `ldnt1*`), predicate/vector `ldr`, logical shifts (`lsl`, `lsr`, `lslr`, `lsrr`), multiply/accumulate (`mad`, `mla`, `mls`, `mul`), predicate logic (`nand`, `nor`, `not`, `orr`, `ptrue`, `ptrues`), prefetches (`prfb`, `prfd`, `prfh`, `prfw`), saturating arithmetic (`sqadd`, `sqsub`, `sqinc*`, `sqdec*`), signed arithmetic (`sadd*`, `smin*`, `smax*`, `smul*`), and stores (`st1*`, `st2*`, `st3*`, `st4*`, `stnt1*`).
- Register/addressing coverage is broad: `z0` through `z31`, `p0` through `p15`, `x0`, `x10`, `x13`, `x17`, `sp`, `xzr/wzr`, scalar lanes such as `z7.h[7]`, and addressing forms with `lsl`, `sxtw`, `uxtw`, `mul vl`, vector-indexed addresses, and immediate offsets.

Dependencies and integration role:
- This file depends on LLVM’s lit/FileCheck infrastructure and `llvm-mca` output formatting.
- It exercises the AArch64 SVE assembler/parser enough for `llvm-mca` to recognize many operand forms, but the visible assertions primarily validate Neoverse V2 scheduling/resource modeling.
- The test acts as a large ABI/tooling regression guard: changes to instruction definitions, scheduling models, resource mappings, or printed instruction canonicalization can all affect these lines.

Risks:
- The test is highly brittle by design. Any legitimate resource-model update or output formatting change can require many synchronized `CHECK-NEXT` edits.
- Because the chunk starts and ends mid-file, the `RUN:` lines, CPU selection, resource-column headers, and actual non-comment instruction bodies are not visible here.
- Dense numeric tables are hard to review manually; accidental copy/paste drift can hide in repeated instruction families.
- The numbers should be read as model expectations for `llvm-mca`, not direct hardware performance guarantees.

Study notes:
- Read by mnemonic family, not linearly. The repeated operand variants show which addressing modes or element widths change modeled pressure.
- Large jumps, such as `sdiv` at `11.00`/`20.00` and `st3*`/`st4*` at `4.50`/`9.00`, are useful anchors for understanding expensive modeled operations.
- Store and load families are good places to compare scalar-base, vector-indexed, and multi-structure addressing costs.
