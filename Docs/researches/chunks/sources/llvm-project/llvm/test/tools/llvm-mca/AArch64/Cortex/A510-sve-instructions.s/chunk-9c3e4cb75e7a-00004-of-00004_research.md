## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A510-sve-instructions.s`

This chunk is the tail of an LLVM `llvm-mca` regression test for AArch64 Cortex-A510 SVE instructions. The visible content is almost entirely `# CHECK-NEXT:` FileCheck expectations for a resource-pressure style table: each line asserts exact per-resource numeric pressure columns followed by the disassembled instruction text.

Important instruction coverage in this chunk is concentrated on unsigned/vector SVE operations and final predicate/vector interleaving operations:

- Unsigned arithmetic/conversion: `uaddwb`, `uaddwt`, `ucvtf`, `udiv`, `udivr`, `uhadd`, `uhsub`, `umax`, `umin`, `uqadd`, `uqsub`, `usqadd`.
- Multiply/dot/matrix forms: `udot`, `umlalb`, `umlalt`, `umlslb`, `umlslt`, `ummla`, `umulh`, `umullb`, `umullt`, `usmmla`.
- SVE vector-length count/inc/dec forms: `uqdecb`, `uqdecd`, `uqdech`, `uqdecp`, `uqdecw`, `uqincb`, `uqincd`, `uqinch`, `uqincp`, `uqincw`.
- Shift/narrow/extend/unpack forms: `uqrshl`, `uqrshlr`, `uqrshrnb`, `uqrshrnt`, `uqshl`, `uqshlr`, `uqshrnb`, `uqshrnt`, `urshl`, `urshr`, `ursra`, `ushllb`, `ushllt`, `uunpkhi`, `uunpklo`, `uxtb`, `uxth`, `uxtw`.
- Predicate and permutation forms: `uzp1`, `uzp2`, `whilege`, `whilerw`, `whilewr`, `wrffr`, `zip1`, `zip2`, plus `xar`.

The key configuration is encoded in the expected numeric columns. Most vector integer ALU-style operations show `0.50 0.50` in adjacent execution-resource columns, implying modeled dual-resource or half-cycle pressure. Predicate operations such as `uzp1/uzp2` on `p` registers, `whilege`, `whilerw`, `whilewr`, and scalar predicate count forms often show `1.00` in a single resource column. Scalar/vector-length count instructions like `uqinc*`/`uqdec*` on `w0`/`x0` show `0.33 0.33 0.33` across three early columns. Integer divide is exceptional: `udiv`/`udivr` show large terminal resource costs, `12.00` for `.s` and `23.00` for `.d`.

Dependencies visible from the chunk are LLVM lit/FileCheck conventions, `llvm-mca`’s table formatting, AArch64 SVE assembly syntax, and the Cortex-A510 scheduling/resource model. The test also depends on exact mnemonic printing and operand canonicalization, for example predicates like `p0/m`, `p7/m`, vector registers `z0`/`z31`, scalar `w0`/`x0`/`wzr`/`xzr`, immediate forms such as `#65280`, and lane-index forms such as `z15.s[1]`.

Its integration role is to pin the Cortex-A510 SVE scheduling model against a broad instruction corpus. Any change in scheduling definitions, instruction itineraries, resource names/order, operand decoding, or `llvm-mca` output formatting can affect these checks. Because this is `CHECK-NEXT`-driven, the test also validates ordering and absence of unexpected intervening output.

Risks and maintenance concerns:

- Highly brittle formatting: whitespace, column order, or resource-name layout changes can break many lines.
- The visible chunk lacks the table header and `RUN:` lines, so the exact command, CPU feature flags, and column names cannot be confirmed from this partial view.
- Large generated-looking expectation blocks are hard to review manually; accidental copy/paste drift in one numeric column could be difficult to spot.
- Model changes may cause broad mechanical updates, but each exceptional value, especially divide costs and predicate/scalar count costs, should be reviewed rather than blindly regenerated.

Study notes: read each row as “expected resource pressure for this exact SVE instruction form on Cortex-A510.” The most useful patterns are the recurring `0.50/0.50` vector cost, `1.00` predicate/reduction-style cost, `0.33/0.33/0.33` scalar count cost, and high `udiv`/`udivr` costs. These patterns are the behavioral signal this test is preserving.
