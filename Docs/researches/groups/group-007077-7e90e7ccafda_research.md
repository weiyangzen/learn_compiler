## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvbb.s`
- Purpose: `llvm-mca` regression for SiFive P870/P800 RVV `Zvbb` instructions plus `vwsll*`, checking instruction-table modeling, per-op resources, and LMUL/SEW scaling.
- Important symbols/config: `RUN: llvm-mca -mtriple=riscv64 -mcpu=sifive-p870 -iterations=1 -instruction-tables=full`; repeated `vsetvli` across fractional and integer LMULs; explicit “Show SEW does not matter” block; `CHECK` asserts opcode names like `VANDN_VV`, `VBREV8_V`, `VROR_VI`, `VWSLL_VI`.
- Dependencies/integration: depends on llvm-mca comment/check format, `FileCheck`, and SiFiveP800 scheduling resources (`SiFiveP800VectorArith`, `SiFiveP800VEXQ0/1`, integer resources for `vsetvli`).
- Risks/study notes: this is broad coverage but brittle because every latency/throughput/resource number is pinned; it documents that most ops are SEW-invariant while throughput scales with LMUL (`[2]`, `[4]`, `[8]` resource multipliers).

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvbc.s`
- Purpose: verifies SiFiveP800 modeling of `Zvbc` carry-less multiply vector ops, restricted to legal `e64` forms.
- Important symbols/config: comment states “These instructions only work with e64”; tests `vclmul{,h}.{vv,vx}` at LMUL `m1/m2/m4/m8`; checks opcode names `VCLMUL_*` and `VCLMULH_*`.
- Dependencies/integration: driven by `llvm-mca ... -instruction-tables=full` and `FileCheck`; uses same P800 vector arithmetic resource model as other RVV tests.
- Risks/study notes: no negative legality coverage here, only performance-model coverage; throughput scales linearly with LMUL, suggesting the scheduler treats these ops as standard vector arithmetic rather than a dedicated crypto pipe.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvkg.s`
- Purpose: checks GHASH/GCM-related `Zvkg` RVV ops on SiFiveP800.
- Important symbols/config: covers `vghsh.vv` and `vgmul.vv` across multiple `vsetvli` states; includes “Show SEW does not matter” by comparing `e32,m4` and `e64,m4`.
- Dependencies/integration: same `llvm-mca`/`FileCheck` pipeline; mapped onto `SiFiveP800VectorArith`, with special worst cases at small fractional LMUL settings.
- Risks/study notes: unusual result is that `e8/mf8` and `e16/mf4` are modeled like LMUL-8 cost, while `e32+` drops to smaller costs; that is a key clue about how this backend derives effective work from legal element grouping rather than raw SEW alone.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvkned.s`
- Purpose: validates AES vector crypto (`Zvkned`) scheduling on P800.
- Important symbols/config: comment restricts to `e32`; exercises round, mix, decrypt, key-schedule, and zero-round ops: `vaesef/em/dm`, `vaeskf1/2.vi`, `vaesz.vs`; checks all opcode spellings and LMUL scaling from `mf2` to `m8`.
- Dependencies/integration: depends on `vsetvli` state being modeled and all ops sharing `SiFiveP800VectorArith`.
- Risks/study notes: only performance/legal-shape coverage, not semantic AES correctness; useful as a compact inventory of all `Zvkned` mnemonics the backend claims to model uniformly.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvknhb.s`
- Purpose: tests SHA-256 vector crypto (`Zvknhb`) timing/resource behavior on P800, including a worst-case baseline before any explicit `vsetvli`.
- Important symbols/config: first bare `vsha2ms.vv` is documented as worst case (`LMUL=8`, `SEW=64`); then `vsha2ms/ch/cl.vv` are checked for `e32/e64` and LMUL `m1..m8`.
- Dependencies/integration: unlike most P800 RVV tests, these ops consume `SiFiveP800VEXQ0` plus `SiFiveP800VectorArith` and have latency 3 rather than 2.
- Risks/study notes: absence of an initial `vsetvli` intentionally tests fallback behavior; backend changes to default LMUL/SEW inference will break the first block immediately.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvksed.s`
- Purpose: covers SM4 vector crypto (`Zvksed`) instruction modeling.
- Important symbols/config: limited to `e32`; tests `vsm4k.vi`, `vsm4r.vv`, `vsm4r.vs` across `mf2` through `m8`; checks 3-cycle latency and LMUL-scaled throughput.
- Dependencies/integration: tied to the same P800 vector execution queue pattern as SHA/AES crypto tests.
- Risks/study notes: all three ops are modeled identically except mnemonic/opcode, so this file is mainly guarding table completeness and LMUL multiplier math.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvksh.s`
- Purpose: validates SM3 vector crypto (`Zvksh`) scheduling data.
- Important symbols/config: `e32` only; tests `vsm3me.vv` and `vsm3c.vi`; `vsm3me` is notably heavier (latency 6) than `vsm3c` (latency 3), with both scaling by LMUL.
- Dependencies/integration: same `llvm-mca` + `FileCheck` structure, using `SiFiveP800VEXQ0`/`VectorArith`.
- Risks/study notes: good backend sanity check because the two ops do not share identical costs; any accidental table deduplication would be caught.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/zfa.s`
- Purpose: scalar floating-point extension (`Zfa`) scheduling test for SiFiveP800.
- Important symbols/config: covers `fli.{h,s,d}` immediate-load forms and `fround{,nx}.{h,s,d}`; checks that `fli` maps to integer/mul resources while `fround*` map to `SiFiveP800FloatArith`.
- Dependencies/integration: depends on full instruction tables and resource-name stability; unlike RVV tests, this exercises scalar FP and integer issue queues together.
- Risks/study notes: the interesting modeling choice is that `fli` is treated like integer-immediate generation, not FP arithmetic; that is likely intentional and worth preserving.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/different-lmul-instruments.s`
- Purpose: proves LLVM-MCA comment instrumentation can override LMUL mid-stream on SiFive X280.
- Important symbols/config: `# LLVM-MCA-RISCV-LMUL M1` then `M8`; same `vadd.vv` is expected to change throughput from `2.00` to `16.00`.
- Dependencies/integration: depends on comment parser inside `llvm-mca`, timeline mode, and X280 vector resource model (`VLEN512SiFive7VA`, `VCQ`).
- Risks/study notes: this is a parser-plus-model integration test; if comments stop mutating analysis state, the second `vadd` will collapse to the wrong cost.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/different-sew-instruments.s`
- Purpose: similar instrumentation test for SEW overrides, using divide as an SEW-sensitive opcode.
- Important symbols/config: comment directives set `LMUL M1`, then `SEW E8`, later `SEW E64`; both `vdiv.vv` instances are modeled identically at 128/128 here.
- Dependencies/integration: uses timeline mode and comment-driven instrumentation state; relies on X280 divider modeling.
- Risks/study notes: despite the filename, this mostly asserts the mechanism accepts SEW directives and produces stable results; because both checked costs match, it is weaker at catching accidental SEW sensitivity changes than other files.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/disable-im.s`
- Purpose: checks `-disable-im` behavior, forcing vector ops to ignore per-instruction LMUL modeling and use a fixed/worst-case path.
- Important symbols/config: LMUL directives `M2`, `M1`, `M8` are present, yet all `vadd.vv` ops check as `RThroughput 16.00`.
- Dependencies/integration: depends on command-line option plumbing, not just comment parsing.
- Risks/study notes: this is a mode-switch regression test; if `-disable-im` only partially disables instrumentation, the first two `vadd`s would shrink incorrectly.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/fractional-lmul-data.s`
- Purpose: validates explicit fractional LMUL data handling for an SEW-sensitive RVV op on X280.
- Important symbols/config: `vdiv.vv` under `e32,mf2` checks `64/64`; under `e8,mf8` checks `16/16`; file notes it is a temporary non-exhaustive legality/perf test.
- Dependencies/integration: relies on LMUL/SEW legality encoded in backend tables and `llvm-mca`’s state tracking via `vsetvli`.
- Risks/study notes: because it spans two fractional settings with different costs, it is a valuable guard against flattening all fractional LMULs to one bucket.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/latency-instrument.s`
- Purpose: tests generic `LLVM-MCA-LATENCY` comment instrumentation independent of RVV.
- Important symbols/config: `# LLVM-MCA-LATENCY 20` before `add a0, a0, a0`; instruction info remains normal (`Latency 3`) but timeline total cycles become 21, showing injected execution delay.
- Dependencies/integration: parser/instrumentation layer plus timeline rendering.
- Risks/study notes: useful to distinguish architectural latency tables from synthetic timeline delay; backend instruction data should not be edited to satisfy this test.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-at-start.s`
- Purpose: minimal happy-path LMUL instrumentation test at file start.
- Important symbols/config: `vsetvli` followed by `# LLVM-MCA-RISCV-LMUL M1`; `vadd.vv` checks `RThroughput 2.00`.
- Dependencies/integration: exercises parser state before first instrumented instruction and normal timeline/resource output.
- Risks/study notes: simplest baseline for LMUL comments; if this fails, more complex region/mid-stream tests are secondary.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-in-middle.s`
- Purpose: verifies LMUL comments can change analysis state after earlier uninstrumented instructions.
- Important symbols/config: first `vadd.vv` has worst-case `16.00`; after `vsetvli` + `# ... MF8`, second `vadd.vv` drops to `1.00`.
- Dependencies/integration: depends on default-fallback policy when no LMUL instrument is active, and on state changes taking effect only for following instructions.
- Risks/study notes: good study case for default-vs-explicit behavior; first instruction intentionally proves `vsetvli` alone is not enough for llvm-mca’s instrumented X280 model.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-in-region.s`
- Purpose: ensures LMUL instrumentation works inside named `LLVM-MCA-BEGIN/END` regions.
- Important symbols/config: region `foo` encloses `vsetvli`, LMUL comment, `vadd`; checks only the region report.
- Dependencies/integration: parser for both region markers and RISCV-LMUL markers.
- Risks/study notes: this guards against comment-state leaks or region slicing bugs when instrument comments live inside a selected code region.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-straddles-region.s`
- Purpose: confirms a region-local LMUL instrument does not affect instructions outside the region.
- Important symbols/config: region `foo` contains one instrumented `vadd`; a trailing `vadd` exists outside but is excluded from checked region stats.
- Dependencies/integration: region filtering plus instrumentation scoping.
- Risks/study notes: important for tooling isolation; a state leak past `LLVM-MCA-END` would be hard to notice elsewhere.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/multiple-same-lmul-instruments.s`
- Purpose: tests repeated identical LMUL directives and later LMUL changes in one stream.
- Important symbols/config: two `M1` directives keep `vadd/vsub` at `2.00`; later `M4` makes both ops `8.00`.
- Dependencies/integration: comment parser must tolerate repeated same-value instruments without resetting incorrectly.
- Risks/study notes: good idempotence test; it also shows the active LMUL persists beyond a single instruction until replaced.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/multiple-same-sew-instruments.s`
- Purpose: analogous persistence/idempotence test for SEW comments using expensive divides.
- Important symbols/config: repeated `SEW E64` keeps `vdiv.vv` and `vdivu.vv` at `128`; later `SEW E32` still checks `128` here.
- Dependencies/integration: combines LMUL and SEW instruments, plus signed/unsigned divide opcodes.
- Risks/study notes: stronger as a parser-state test than as a differential SEW-cost test, since the checked costs do not change across directives.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/needs-sew-but-only-lmul.s`
- Purpose: verifies that specifying LMUL without SEW falls back to worst-case SEW for SEW-sensitive ops.
- Important symbols/config: comment says exactly that; first `vdiv.vv` follows `LMUL M1` only, second adds `SEW E8`; both remain `128/128`.
- Dependencies/integration: fallback logic inside the RISCV instrumentation layer.
- Risks/study notes: documents intended policy clearly; if backend later infers SEW from preceding `vsetvli`, this test would need deliberate revision.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/no-vsetvli-to-start.s`
- Purpose: checks X280 default behavior before any `vsetvli`.
- Important symbols/config: first `vadd.vv` is worst-case `16.00`; after `vsetvli e8,m1`, second `vadd.vv` becomes `2.00`.
- Dependencies/integration: pure `vsetvli`-driven modeling without comment instruments.
- Risks/study notes: complements the instrumentation tests by proving normal architectural state tracking still works when explicit comments are absent.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/reductions.s`
- Purpose: exhaustive X280 throughput/latency matrix for RVV reduction instructions, covering integer, widening integer, FP widening reduction, and FP min/max reductions over many legal `(SEW,LMUL)` pairs.
- Important symbols/config: 206 instructions; repeated `vsetvli` scaffolding; op families include `vred*`, `vwred*`, `vfwredosum/usum`, `vfredmax/min`; comments document excluded illegal combinations.
- Dependencies/integration: heavily depends on X280 vector reduction scheduling tables, legality filtering, and accurate `vsetvli` state interpretation.
- Risks/study notes: highest-maintenance file in this group because it pins hundreds of numeric expectations; strongest value is as a map of how reduction cost grows with LMUL and sometimes explodes for widening FP reductions (`48 -> 1536`).

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/riscv-lmul-instrument-no-data-is-err.s`
- Purpose: negative parser test for missing LMUL instrument payload.
- Important symbols/config: malformed comment `# LLVM-MCA-RISCV-LMUL`; checks exact diagnostic text and caret location.
- Dependencies/integration: comment parser/error reporter, `not llvm-mca`, `FileCheck`.
- Risks/study notes: diagnostic wording is pinned; useful for UX stability but brittle to message refactors.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/riscv-sew-instrument-no-data-is-err.s`
- Purpose: negative parser test for missing SEW payload.
- Important symbols/config: malformed `# LLVM-MCA-RISCV-SEW`; checks “Failed to create RISCV-SEW instrument with no data”.
- Dependencies/integration: same error path machinery as LMUL negative test.
- Risks/study notes: small but important guard that SEW and LMUL use distinct validation paths/messages.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-at-start.s`
- Purpose: minimal happy-path SEW instrumentation test.
- Important symbols/config: `LMUL M1` plus `SEW E8` before `vdiv.vv`; checks 128-cycle/throughput divide and truncated timeline due to long execution.
- Dependencies/integration: parser state for both directives and X280 divider model.
- Risks/study notes: basic baseline that later region/middle tests build on; because `vdiv` is long-running, timeline truncation itself is also part of the expected behavior.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-in-middle.s`
- Purpose: verifies SEW can be overridden mid-stream and that missing SEW uses worst-case fallback.
- Important symbols/config: first `vdiv.vv` has no SEW instrument and checks worst-case `1024`; after `LMUL M8` + `SEW E64`, second `vdiv.vv` is also `1024`.
- Dependencies/integration: fallback policy plus explicit instrument state changes.
- Risks/study notes: comments explain intended semantics better than the numbers do; both instructions matching is deliberate, because worst-case on X280 is smallest SEW and `M8/E64` lands at the same cost here.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-in-region.s`
- Purpose: region-scoped happy-path SEW instrumentation test.
- Important symbols/config: region `foo` encloses `vsetvli e64,m1`, `LMUL M1`, `SEW E64`, then `vdiv.vv`; checks only region-local report.
- Dependencies/integration: combines region markers with RISCV-specific instrumentation.
- Risks/study notes: ensures region slicing does not strip or misorder adjacent instrumentation comments.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-straddles-region.s`
- Purpose: confirms SEW/LMUL instruments inside a region do not affect trailing code outside the region.
- Important symbols/config: same region body as previous file, followed by another `vdiv.vv` outside region that is intentionally ignored by checked output.
- Dependencies/integration: region isolation in parser and report generator.
- Risks/study notes: identical structure to LMUL straddle test; together they verify both instrument kinds obey region bounds.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/strided-load-store.s`
- Purpose: large matrix test for X280 strided vector load cost modeling across many legal LMUL/SEW combinations.
- Important symbols/config: despite filename, visible code covers only loads (`vlse8/16/32/64.v`); instruction counts shrink where larger LMUL makes some encodings illegal/unrepresentable; latencies/throughputs scale dramatically from `8` to `512`.
- Dependencies/integration: depends on vector memory model, legality rules, and `vsetvli` state; resource checks show pressure on `VCQ` and especially `VL`, not `VA`.
- Risks/study notes: file is effectively a generated cost table; absence of store instructions suggests the name is historical or paired elsewhere, so avoid inferring store coverage from this file alone.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/strided-load-x0.s`
- Purpose: compares strided loads with arbitrary stride register vs `x0` stride and against unit-stride `vle*`, under two SEWs.
- Important symbols/config: `vlse*.v` with `a2` and `zero`, then `vle*`; at `e32,m1` strided loads cost `19/16` while `vle*` are much cheaper; at `e64,m1` strided loads drop to `11/8`.
- Dependencies/integration: vector load scheduling plus operand-special-case handling; backend currently models `x0` stride the same as nonzero stride.
- Risks/study notes: key takeaway is `vlse(..., zero)` is not folded to `vle` in the performance model; if that changes, this file should catch it.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/unknown-instrument-is-err.s`
- Purpose: negative test for unrecognized `LLVM-MCA-*` comment type.
- Important symbols/config: malformed `# LLVM-MCA-UNKNOWN M1`; checks explicit “Unknown instrumentation type” diagnostic.
- Dependencies/integration: parser dispatch and diagnostic formatting.
- Risks/study notes: protects against silent ignoring of misspelled instrumentation comments.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/unknown-lmul-is-err.s`
- Purpose: negative validation test for invalid LMUL token.
- Important symbols/config: `# LLVM-MCA-RISCV-LMUL MF9`; checks failure text includes bad payload.
- Dependencies/integration: LMUL enum/parser validation.
- Risks/study notes: useful for guarding accepted-token set; if future RVV variants add new LMUL spellings, this test may need updating intentionally.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/unknown-sew-is-err.s`
- Purpose: negative validation test for invalid SEW token.
- Important symbols/config: `# LLVM-MCA-RISCV-SEW E99`; checks payload-specific failure text.
- Dependencies/integration: SEW parser validation and error reporting.
- Risks/study notes: mirrors LMUL negative test; together they define the user-facing contract for RISCV instrumentation comment syntax.
