## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-sve-instructions.s`

This chunk is a FileCheck expectation block for an `llvm-mca` AArch64 Neoverse V1 SVE instruction test. It records expected per-resource pressure/output rows for many SVE instructions, with each `# CHECK-NEXT:` line tying one formatted `llvm-mca` result row to a specific instruction spelling.

Important visible instruction coverage includes SVE stores (`st1b/st1d/st1h/st1w`, `st2*`, `st3*`, `st4*`, `stnt1*`, `str p`, `str z`), arithmetic and saturating operations (`sub`, `subr`, `uqadd`, `uqsub`, `uabd`, `umax`, `umin`, `umulh`, `udiv`, `udivr`), dot/matrix operations (`sudot`, `udot`, `usdot`, `ummla`, `usmmla`), unpack/extend/shuffle operations (`sunpk*`, `uunpk*`, `sxt*`, `uxt*`, `tbl`, `trn*`, `uzp*`, `zip*`), predicate/count operations (`while*`, `wrffr`, `uqinc*`, `uqdec*`, `uqincp`, `uqdecp`), and reductions/conversions (`uaddv`, `umaxv`, `uminv`, `ucvtf`).

The numeric columns are expected resource-pressure values. The visible pattern distinguishes instruction classes: many simple vector integer operations show `0.50 0.50` on vector execution resources, predicate shuffles often show `1.00` on a predicate-related resource, while multi-register stores scale up noticeably (`st3*` around `2.50`, `st4*` around `4.50`). Some indexed/scaled stores add extra pressure compared with base forms, especially `st1*.s` gather-like forms.

Dependencies are test-harness level rather than source-code imports: the file depends on LLVM’s integrated AArch64 assembler/parser accepting these SVE spellings, `llvm-mca` producing stable Neoverse V1 scheduling/resource output, and FileCheck matching exact row order and formatting.

Its integration role is regression coverage for the Neoverse V1 scheduling model. Any change to AArch64 SVE instruction itineraries, processor resource definitions, instruction aliases, formatting, or `llvm-mca` output order can require updates here.

Main risks are brittleness and size. The test is highly exact: whitespace, resource column placement, instruction canonicalization, and small scheduling-model changes will break many `CHECK-NEXT` lines. Because this is only the final chunk, the `RUN:` lines, resource header, and original assembly inputs are not visible here, so the precise command configuration and full table schema cannot be confirmed from this excerpt alone.

Study notes: read each row as “expected modeled resource pressure for this SVE instruction on Neoverse V1.” For debugging failures, compare the failing mnemonic class first, not just the individual line: store groups, predicate shuffles, vector ALU ops, reductions, and count/inc/dec instructions each have distinct pressure signatures.
