## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A510-sve-instructions.s`

**Purpose:** This chunk is a large LLVM `llvm-mca` regression-test expectation block for AArch64 SVE instructions on the Cortex-A510 scheduling model. It verifies predicted instruction characteristics, resource units, and resource pressure output using `FileCheck` `# CHECK` / `# CHECK-NEXT` directives.

**Important content:** The visible chunk checks many SVE instruction families, including signed/unsigned arithmetic, saturating arithmetic, widening/narrowing operations, predicate operations, comparisons, floating-point arithmetic, crypto/vector operations, table operations, loads/stores, and vector-length-dependent scalar operations. It encodes expected values for uops, latency, reciprocal throughput, memory markers (`*`), and unsupported/unknown flags (`U`) where applicable, for example `setffr`, `wrffr`, gather/scatter-style `ld1*`/`st1*`, `sdiv`/`udiv`, `fdiv`, `fsqrt`, and multi-vector stores.

**Configuration and symbols:** There are no functions or program symbols in this chunk. The key “configuration” is the expected Cortex-A510 resource model naming:
`CortexA510UnitALU0`, `CortexA510UnitALU12`, `CortexA510UnitB`, `CortexA510UnitDiv`, `CortexA510UnitLd1`, `CortexA510UnitLdSt`, `CortexA510UnitMAC`, `CortexA510UnitPAC`, `CortexA510UnitVALU0`, `CortexA510UnitVALU1`, `CortexA510UnitVMAC`, and `CortexA510UnitVMC`.

**Dependencies:** This test depends on LLVM’s AArch64 assembler/disassembler acceptance for the listed SVE syntax, `llvm-mca` output formatting, FileCheck matching behavior, and the Cortex-A510 scheduling definitions that assign latency/throughput/resource pressure. The visible content does not show the `RUN:` line, target flags, or command invocation.

**Integration role:** The chunk acts as a golden-output contract for the Cortex-A510 machine model. Changes to AArch64 instruction definitions, SVE parsing/printing, scheduling classes, resource mappings, or `llvm-mca` table formatting can affect this file.

**Risks:** The test is highly brittle by design: small legitimate scheduler-model changes can require many updates. Exact `CHECK-NEXT` sequencing means inserted, removed, reordered, or reformatted instructions will fail. Large aggregate resource-pressure totals also make localized model changes produce broad diffs.

**Study notes:** Read this as data, not executable assembly logic. The most useful patterns are: scalar/vector ALU work commonly maps to `VALU0/VALU1`, vector MAC-style operations to `VMAC`, memory operations to `Ld1`/`LdSt`, and expensive bit/FP divide/sqrt operations to specialized long-latency resources. The test is valuable for learning how LLVM encodes microarchitectural expectations for SVE on Cortex-A510.
