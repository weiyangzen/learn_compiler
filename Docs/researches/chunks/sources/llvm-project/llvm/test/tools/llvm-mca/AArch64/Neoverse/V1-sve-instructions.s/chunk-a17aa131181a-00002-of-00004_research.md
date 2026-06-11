## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-sve-instructions.s`

This chunk is part of a large LLVM `llvm-mca` regression test for AArch64 Neoverse V1 SVE instruction scheduling data. The visible content is almost entirely `FileCheck` expectations for llvm-mca output: per-instruction micro-op count, latency, reciprocal throughput, load/store/side-effect flags, resource cycles, and Neoverse V1 execution resource usage.

Important visible mechanisms:

- `# CHECK-NEXT:` enforces exact output ordering and exact scheduler-model values.
- Instruction rows cover many SVE families: first-fault/non-faulting loads (`ldff1*`, `ldnf1*`), non-temporal loads/stores (`ldnt1*`, `stnt1*`), scalar/vector `ldr`/`str`, shifts (`lsl`, `lsr`, `asr` variants), multiply-add/subtract (`mad`, `mla`, `mls`, `msb`, `mul`), predicate ops (`mov`, `movs`, `ptrue`, `ptrues`, `ptest`, `while*`, `zip/uzp/trn` predicate forms), prefetches (`prfb/prfd/prfh/prfw/prfm`), reductions, integer div, dot/matrix ops, saturating inc/dec, and structured stores (`st1*` through `st4*`).
- Opcode names in the checked output, such as `GLDFF1SH_D_SXTW_SCALED`, `LDNF1B_IMM`, `CPY_ZPmR_D`, `PTRUE_S`, `SQDECP_ZP_D`, and `ST4W_IMM`, bind assembly syntax to LLVM MC instruction IDs.
- The resource map defines Neoverse V1 units: `V1UnitB`, `V1UnitD`, `V1UnitFlg`, `V1UnitL2`, `V1UnitL01`, `V1UnitM0`, `V1UnitM1`, `V1UnitS`, and vector units `V1UnitV0` through `V1UnitV3`.
- The visible aggregate pressure line records high total pressure on `V1UnitV0`, `V1UnitV1`, `V1UnitM0`, and load resources, reflecting the test’s broad SVE coverage rather than a realistic loop kernel.

Dependencies and integration role:

- Depends on LLVM’s lit/FileCheck test flow, llvm-mca output formatting, AArch64 assembly parsing, SVE instruction definitions, and the Neoverse V1 scheduling model.
- Acts as a golden-output test for ABI/binary-tooling-adjacent behavior: instruction recognition, aliases such as `mov` mapping to `ORR`, `CPY`, `DUP`, or `SEL`, and target scheduling metadata exposed by llvm-mca.
- The resource-pressure-by-instruction block replays individual instruction resource usage, so changes in scheduling resources or llvm-mca formatting can fail this test even if assembly encoding is unchanged.

Risks and study notes:

- This is highly brittle by design: any scheduler-model correction, alias-printing change, or llvm-mca table-format change requires coordinated expectation updates.
- The chunk starts and ends mid-file, so the visible resource-pressure section references earlier instructions (`abs`, `add`, `and`, etc.) whose assembly source lines are not visible here.
- Watch aliases carefully: apparent assembly mnemonics like `mov`, `not`, and `orr` may validate different underlying MC opcodes.
- Load/store flags and resource pressure are central: SVE gather/scatter, first-fault loads, prefetches, and structured stores have distinct unit usage that this file locks down.
