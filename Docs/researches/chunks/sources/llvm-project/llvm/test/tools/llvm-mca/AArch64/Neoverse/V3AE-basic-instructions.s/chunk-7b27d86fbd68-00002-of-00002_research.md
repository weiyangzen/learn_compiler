## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-basic-instructions.s`

This chunk is a FileCheck-heavy regression test for `llvm-mca` output on AArch64 Neoverse V3AE basic instructions. The visible content is almost entirely `# CHECK-NEXT:` expectations for per-instruction resource pressure values, paired with the instruction text that should appear in llvm-mca’s report.

Important visible coverage includes AArch64 loads/stores across many addressing modes: post-indexed, pre-indexed, unprivileged `ldtr/sttr`, unsigned offset, register-offset, pair load/store `ldp/stp`, and non-temporal pair `ldnp/stnp`. It covers scalar GPR and SIMD/FP register widths (`b/h/s/d/q`, `w/x`), zero registers, `sp`, sign-extending loads (`ldrsb`, `ldrsh`, `ldrsw`), and boundary-looking immediates such as `#255`, `#-256`, `#32760`, `#65520`, `#1008`, and `#-1024`.

The later part covers logical/data-processing instructions and aliases: `and`, `ands`, `eor`, `orr`, `bic`, `bics`, `eon`, `orn`, `tst`, `mov`, `movz`, `movk`, plus PC-relative address forms `adr` and `adrp`. Control-flow coverage includes `tbz`, `tbnz`, unconditional branches `b`, calls `bl/blr`, indirect branch `br`, returns `ret`, and exception/system-return forms `eret` and `drps`. `msr DAIFSet, #0` is also checked.

The dependency surface visible here is LLVM’s lit/FileCheck convention and llvm-mca’s exact textual resource-pressure table format. The numeric columns are unnamed in this chunk, but the repeated values encode expected use of Neoverse V3AE modeled execution resources. Loads commonly show `0.33` across three load-side columns; stores often show `0.50` in store-related columns; pair/sign-extending/vector forms vary, for example `ldpsw` shows `1.00` in load columns and `q` pair operations show larger pressure.

Integration role: this is a scheduler-model conformance test. It protects the AArch64 Neoverse V3AE scheduling/resource model and llvm-mca formatting from accidental changes by asserting exact resource distribution for a broad instruction matrix.

Risks: the test is intentionally brittle. Any legitimate scheduler model tuning, instruction alias printing change, table-column formatting change, or resource-name/order change can require many expectation updates. Because this chunk starts mid-file and lacks the `RUN:` lines and table header, the exact llvm-mca invocation and resource-column identities are not visible here. Study this as generated or table-derived golden output rather than hand-authored algorithmic logic.
