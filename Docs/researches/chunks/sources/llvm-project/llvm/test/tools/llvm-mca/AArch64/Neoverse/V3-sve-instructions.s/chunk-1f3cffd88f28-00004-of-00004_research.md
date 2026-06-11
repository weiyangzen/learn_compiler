## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3-sve-instructions.s`

**Purpose:** This visible chunk is a large `FileCheck` expectation block for an `llvm-mca` AArch64 Neoverse V3 SVE instruction test. It checks the per-instruction resource pressure table emitted for many SVE operations.

**Important symbols/configuration:** There are no functions or labels in view, only `# CHECK-NEXT:` directives. Each line expects exact table columns plus an instruction mnemonic. Covered instruction families include `sqinc*`, `sqrd*`, `sqrsh*`, `sqsh*`, `st1*`/`st2*`/`st3*`/`st4*`, `stnt1*`, `str`, `sub`, `tbl`/`tbx`, `trn*`, `uzp*`, `zip*`, `while*`, `uq*`, `uadd*`, `udiv`, `udot`, `umull*`, and related SVE signed/unsigned arithmetic, narrowing, widening, predicate, permute, and store forms.

**Dependencies:** The chunk depends on LLVM’s test runner conventions, `FileCheck`, `llvm-mca` output formatting, the AArch64 SVE parser/printer, and the Neoverse V3 scheduling/resource model. The numeric columns are resource-pressure expectations; resource names are not visible in this chunk.

**Integration role:** This acts as a regression lock for how Neoverse V3 models SVE instruction resource usage. It covers scalar/vector variants, predicate registers `p0`-`p15`, vector registers `z0`-`z31`, general registers, immediate forms, indexed vector operands, predicated forms, and SVE memory addressing such as `mul vl`, shifted index, signed/unsigned extend, and vector-indexed stores.

**Risks:** The checks are intentionally brittle: spacing, column count, ordering, and exact numeric values must match `llvm-mca` output. Any scheduler-model change, resource renaming/reordering, output-format change, or instruction alias printing change can cause broad failures. Because this is a partial chunk, the `RUN:` lines, check prefix setup, and resource header are not visible.

**Study notes:** Treat this as generated or table-driven test data rather than hand-authored logic. Useful review targets are mismatched instruction variants, suspicious pressure outliers such as high-cost stores or `udiv` values, and consistency across element sizes/forms. For edits, preserve `CHECK-NEXT` sequence and verify with the exact test command from the file header.
