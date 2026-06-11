## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-sve-instructions.s`

This chunk is the tail of an LLVM `llvm-mca` regression test for AArch64 SVE instructions on the Cortex C1Ultra model. The visible content is almost entirely `# CHECK-NEXT:` FileCheck expectations, validating the resource-pressure table emitted by `llvm-mca` for many SVE instructions.

Important visible mechanisms:

- `# CHECK-NEXT:` enforces exact adjacent output lines, making this test sensitive to ordering, spacing, numeric formatting, and instruction spelling.
- The rightmost field is the instruction under test; preceding columns are expected per-resource pressure values.
- Most vector integer/SVE operations here show repeated `0.17` pressure across six adjacent resource columns.
- Predicate operations such as `uzp1/uzp2 p...`, `whilege`, `whilerw`, and `whilewr` show `0.50 0.50` on a different resource pair.
- `wrffr` shows `1.00` on one resource column.
- `urecpe` and `ursqrte` show `0.25 0.25 - 0.25 0.25 -`, distinguishing them from the common `0.17` pattern.

Visible instruction coverage includes unsigned saturating/narrowing/extension operations (`uqshrnt`, `uqsub`, `uqsubr`, `uqxtnb`, `uqxtnt`, `uxtb`, `uxth`, `uxtw`), unsigned rounding shifts and accumulates (`urhadd`, `urshl`, `urshlr`, `urshr`, `ursra`, `usra`), widening/narrowing arithmetic (`ushllb/t`, `usublb/t`, `usubwb/t`, `uunpkhi/lo`), matrix multiply (`usmmla`), predicate/vector interleaves (`uzp1/2`, `zip1/2`), loop predicate generation (`whilege`, `whilerw`, `whilewr`), first-fault register write (`wrffr`), and crypto-style rotate/XOR (`xar`).

Dependencies and integration role:

- Depends on LLVM’s lit/FileCheck test infrastructure and `llvm-mca` output stability.
- Depends on the AArch64 SVE assembler/parser accepting the listed operands and element widths.
- Depends on the Cortex C1Ultra scheduling/resource model producing these exact pressure values.
- Serves as a regression fixture for ABI/binary-tooling-adjacent behavior: instruction modeling, scheduling data, and performance-analysis output rather than executable runtime semantics.

Risks:

- Very brittle to legitimate scheduler model changes: changing one resource mapping or throughput value requires updating many `CHECK-NEXT` lines.
- Exact whitespace/table formatting changes in `llvm-mca` can fail the test even if scheduling semantics are unchanged.
- This chunk lacks the table header and `RUN:` lines, so the resource-column identities and command flags are not visible here.
- The file appears large and mechanically generated or semi-generated; manual edits risk inconsistent coverage or misaligned expectations.

Study notes:

- Treat this as expected output, not source assembly alone.
- The key thing to study is pattern consistency: most vector data-path SVE ops map to the same six `0.17` resource columns, predicate ops map to a `0.50/0.50` pair, and special estimate ops have distinct `0.25` patterns.
- When modifying Cortex C1Ultra scheduling data, this file is likely to reveal broad downstream expectation changes.
