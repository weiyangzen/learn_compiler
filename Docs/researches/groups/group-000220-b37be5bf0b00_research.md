## `sources/binutils-gdb/gas/testsuite/gas/arm/msr-reg.s`
Positive syntax-coverage test for ARM `msr` special-register operands under `.syntax unified`; it enumerates APSR/CPSR/SPSR names and every flag-field permutation, including deprecated `msr APSR,r9`. Dependencies are the ARM parser and status-register operand decoder; integration-wise this is a broad accept-list test, and the main risk is regressions in alias normalization or flag-combination parsing.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mul-overlap-v6.s`
Small ARMv6T2 acceptance test for multiply destination/source overlap, enabled by `.arch armv6t2`; `foo` exercises `mul`, `mla`, and `mls` then returns with `bx lr`. It isolates architecture-gated overlap rules, so study it against the non-v6 sibling to see where GAS should start accepting `mls`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mul-overlap.s`
Baseline multiply-overlap test without an explicit enabling architecture; `foo` adds `umull` and `smlalbb` cases on top of `mul/mla/mls`. Its role is to pin default-parser behavior for overlapping operands, with risk centered on assembler diagnostics changing as architectural defaults or overlap checks evolve.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-arch-ext.s`
Minimal MVE enablement test that requires both `.arch armv8.1-m.main` and `.arch_extension mve` before accepting `asrl`. It exists to prove the feature gate path, so the key study note is that the instruction is valid only after both architecture and extension state are set.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-ext.s`
Even smaller MVE gate test using only `.arch_extension mve` plus unified syntax to assemble `asrl`. This checks whether the extension directive alone flips the parser state; risk is ambiguity if default architecture assumptions change.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-ldst.s`
Positive MVE load/store-multiple test using `.arch_extension dsp` and `.arch_extension mve` in Thumb mode, with `.irp` loops over writeback base registers for `vldmia/vldmdb/vstmia/vstmdb`. It targets base-register admissibility and mnemonic decoding; watch for regressions in register-class filtering or writeback syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-scalar-vmul-it.s`
Thumb IT-block acceptance test for scalar `vmullt` forms on `s` and `d` registers under `itt lt`. It verifies that these scalar VMUL-family mnemonics coexist correctly with classic IT conditioning, a corner where MVE/VFP parser paths can collide.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-shift-bad.s`
Negative corpus for MVE shift-family mnemonics like `asrl`, `lsll`, `sqrshrl`, `uqrshll`, `uqshlgt`, and `urshrlle`. It deliberately feeds illegal immediates, wrong register classes, malformed predication, and bad arities; integration-wise this is a reject-list test, and the study point is the exact immediate ranges and operand-shape rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-shift.s`
Positive companion for MVE scalar shift mnemonics, covering immediate and register forms plus predicated `t/e` variants under `ITEE gt`. It exercises the accepted operand space and predicate-suffix plumbing; compare directly with `mve-shift-bad.s` to recover legal ranges.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-tailpredloop-bad.s`
Negative tail-predication loop test for `wlstp`, `dlstp`, `letp`, and related loop setup/exit instructions in Thumb mode. It stresses illegal IT-block use, forbidden base registers (`pc`, `sp`), malformed label usage, and wrong operand counts; this is important because loop-control mnemonics are parser-special and easy to overaccept.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-tailpredloop.s`
Positive tail-predication loop coverage using `.irp` to generate `wlstp` and `dlstp` across data widths and allowed general registers, plus `le`, `letp`, and `lctp` under both plain and IT-predicated forms. It defines the accepted syntax envelope for MVE loop control and is best read alongside the bad variant.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabav-bad.s`
Reject-list for `vabav` horizontal absolute-difference accumulate, covering invalid element types, forbidden destination registers (`r13`, `r15`), illegal IT use, and broken `vpst`/`t` suffix combinations. This guards the reducer instruction’s stricter operand and predication rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabav.s`
Positive `vabav` test driven by `all_rqq` macros over scalar GPR destinations and `q` sources for signed/unsigned 8/16/32-bit variants, plus valid `vpst`-controlled `t/e` forms. It integrates the mnemonic family into the assembler’s reduction-instruction path and shows that only non-SP/non-PC general registers are intended destinations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabd.s`
Acceptance test for vector absolute difference `vabd` over integer and floating element types, generated across many `q` combinations with predicated `t/e` examples. Its purpose is broad decode coverage for a ternary vector op; the useful study note is that both `.f16` and `.f32` are valid here, unlike several nearby MVE integer-only families.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabsneg-bad-1.s`
Negative test for `vabs`/`vneg` using integer-predicate misuse, unsupported data types, illegal IT predication, and invalid interaction with `vpst`. This variant focuses on `.s32` legality versus bad polymorphic forms and helps pin which element types are supported for absolute/negate.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabsneg-bad-2.s`
Second negative `vabs`/`vneg` corpus, similar structure but centered on floating-point predication misuse (`vnegeq.f32`, `vneg.f32` under `vpst`). The pair of bad files suggests separate diagnostic paths for integer and floating encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabsneg.s`
Positive coverage for `vabs` and `vneg` over signed integer and float element types, with macro-generated register combinations and `vpst` examples. It defines the supported type matrix and predicate suffix behavior for these unary MVE ops.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vadc-bad.s`
Negative test for `vadc`/`vadci`, rejecting unsupported element sizes and invalid IT/VPST predication patterns. Since carry-propagating ops often have narrower encodings, this file exists to keep GAS from treating them like general ternary vector arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vadc.s`
Positive `vadc.i32` and `vadci.i32` coverage over many `q` registers, plus predicated `t/e` forms. Important symbols are the `.irp` operand sweeps; integration role is to confirm that only the 32-bit integer form is accepted.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddlv-bad.s`
Reject-list for long vector reduction `vaddlv`/`vaddlva`, testing bad types, bad accumulator/source GPR choices, `sp` misuse, and illegal IT/VPST conditioning. It documents that these reducers have a narrow legal signature: scalar GPR accumulator plus `q` source, only certain widths.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddlv.s`
Positive long-add reduction coverage for `.s32`/`.u32` across legal GPR pairs and `q` sources, with `vpst` `t/e` variants. It anchors the accepted reducer syntax and is a good reference for legal destination/source register classes.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsub-it-bad.s`
Negative IT-block test for scalar `vadd`/`vsub` forms using mismatched suffixes and illegal vector-lane forms in classic IT. The file exists because scalar floating add/sub share naming with MVE vector mnemonics, so parser disambiguation is fragile.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsub-it.s`
Positive scalar IT-block coverage for `vadd`/`vsub` on `s`/`d` registers with `.f32` and `.f64` encodings, including two-operand aliases. It tests old VFP-style scalar syntax under Thumb IT blocks, not MVE vector predication.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsub.s`
Large positive matrix for vector `vadd`/`vsub` across integer and float element types, both `q,q,q` and `q,q,r` forms, plus `vpst` predicated variants. The macros are the key machinery; study notes are that some MVE arithmetic permits a scalar GPR third operand and that predication is via `t/e`, not IT.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsubabd-bad-1.s`
Negative coverage for `vadd`, `vsub`, and `vabd` with unsupported datatypes, illegal predication, and forbidden `sp/pc` scalar operands. This variant emphasizes integer-size restrictions and q-vs-r third-operand validation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsubabd-bad-2.s`
Second reject-list for the same family, centered on floating-point forms and further predication misuse. Together with bad-1, it splits type-matrix errors from predicate/operand-shape errors.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddv-bad.s`
Negative test for `vaddv`/`vaddva` reducers, rejecting unsupported types, bad destination GPRs, and invalid IT/VPST usage. It protects the special reduction encoding from being parsed like ordinary vector arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddv.s`
Positive reducer test for `vaddv`/`vaddva` over legal signed/unsigned widths to scalar GPRs, with `vpst` examples. It shows the supported reduction type set and legal result register class.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vand-bad.s`
Reject-list for `vand` in both vector-vector and immediate forms, mostly about illegal IT conditioning and bad immediates/types. The immediate cases are especially ABI-relevant because they encode through restricted modified-immediate patterns.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vand.s`
Positive `vand` coverage across many typed aliases and immediate encodings, including several specific modified-immediate bit patterns and predicated `t/e` forms. It is effectively a decode/encoding matrix for MVE logical-and plus constant folding.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vbic-bad.s`
Negative equivalent for `vbic`, with illegal IT predication, invalid immediate types, and out-of-range immediates. The value set is chosen to catch modified-immediate acceptance bugs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vbic.s`
Positive `vbic` matrix over vector and immediate forms, showing legal constant encodings for `.i16/.i32` and valid `vpst` `t/e` suffixes. This complements `vand/vorr/vorn/vmvn` by covering another logical-immediate family member.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vbrsr-bad.s`
Negative test for `vbrsr`, rejecting unsupported widths, wrong operand classes, and illegal IT/VPST predication. It exercises a less-common MVE bit-reverse/shift-style instruction whose parser path could otherwise inherit overly general rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vbrsr.s`
Positive `vbrsr` coverage for widths 8/16/32 over `q,q,r` signatures and `vpst`-controlled suffixes. The register sweeps establish accepted operand classes and show no immediate form exists.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcadd-bad-1.s`
Negative `vcadd` corpus aimed at integer forms: invalid type suffixes, bad rotation constants, destructive aliasing, and illegal IT/VPST predication. The rotation operand is the key configuration dimension here.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcadd-bad-2.s`
Second `vcadd` reject-list focusing on floating types and more illegal rotation/predication combinations. The split strongly suggests different decode tables for integer-complex and float-complex forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcadd.s`
Extensive positive coverage for `vcadd` across integer and float element types, legal rotations `#90/#270`, and numerous destination/source alias patterns managed by helper macros. It is a good study file for destructive-destination constraints and the legal rotation domain.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcls-bad.s`
Negative test for `vcls`, rejecting float/unsigned/size-only forms and illegal IT/VPST predication. It demonstrates that `vcls` is signed-integer only in MVE.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcls.s`
Positive `vcls` coverage for `.s8/.s16/.s32` with broad register combinations and predicated suffix examples. Integration role is straightforward decode validation for this unary signed-only instruction.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vclz-bad.s`
Reject-list for `vclz`, rejecting float and 64-bit forms plus illegal IT/VPST predicate usage. The study note is that `vclz` accepts integer widths only.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vclz.s`
Positive `vclz` matrix over `.i8/.i16/.i32` and `q` combinations, with `vpst` suffix coverage. It complements `vcls` by defining the accepted integer-only zero-count syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmla-bad-1.s`
Very small reject-list for `vcmla`, showing that rotation `#0` on both `.f16` and `.f32` is invalid in this specific context. It likely targets an encoding subset distinction between `vcadd` and `vcmla`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmla-bad-2.s`
Broader `vcmla` negative corpus: bad rotation, destructive aliasing, unsupported types, and illegal IT/VPST predication. This is the main guardrail file for complex multiply-accumulate syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmla.s`
Positive `vcmla` matrix over `.f16/.f32`, legal rotations `#0/#90/#180/#270`, and careful destination/source alias patterns generated per destination register. It encodes the destructive-destination constraints and valid complex-rotation space.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmp-bad-1.s`
Negative comparison test for integer-style `vcmp`, with illegal condition-code families, wrong operand classes, unsupported sizes, and forbidden `sp` use. This file matters because `vcmp` condition-code legality depends on signedness/type, not just operand count.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmp-bad-2.s`
Floating-point `vcmp` reject-list, focused on wrong conditions, bad widths, `sp` misuse, and illegal IT/VPST predication. It complements bad-1 by separating float compare rules from integer compare rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmp.s`
Positive `vcmp` coverage for vector-vector and vector-register comparisons across `.f16/.f32`, integer equality, unsigned `cs/hi`, and signed relational conditions, plus `vpst` examples. This is the clearest executable spec for compare-condition/type compatibility.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmul-bad-1.s`
Minimal reject-list showing illegal `vcmul` forms such as bad rotations and unsupported integer typing. It exists to keep the complex multiply decoder from accepting `vcadd`-style patterns.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmul-bad-2.s`
Larger negative set for `vcmul`: wrong types, bad rotations, destructive aliasing, and illegal IT/VPST predication. It is the main rejection oracle for complex multiply syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmul.s`
Positive `vcmul` matrix for `.f16/.f32` with all legal rotations and destination-aware alias exclusions, plus predicated `t/e` examples. Study note: helper macros encode nontrivial destination/source overlap rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vctp-bad.s`
Negative `vctp/vctpt` test rejecting `sp/pc` operands, typed suffix spellings like `.s8/.u16/.f32`, and bare `vctpt` usage outside predication expectations. It validates that only lane-count forms `.8/.16/.32/.64` and normal GPRs are legal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vctp.s`
Positive lane-count predicate-creation test for `vctp` and predicated `vctpt` over a handful of legal GPRs. This file is the concise acceptance spec for MVE tail predicate setup.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-1.s`
Positive fixed-point conversion test for `vcvt` forms that take an immediate scale, covering half- and single-precision signed/unsigned roundtrips plus predicated `t/e` forms. The immediate sets are the important configuration surface: they define legal fractional-bit ranges.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-2.s`
Positive non-immediate `vcvt` matrix for the same integer/float conversion families. It complements `mve-vcvt-1.s` by covering the plain type-conversion opcodes without fractional scaling.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-3.s`
Positive top/bottom half conversion coverage using `vcvtt` and `vcvtb` between `.f16` and `.f32`, with predicated variants. This file isolates the lane-half-selection syntax distinct from general `vcvt`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-4.s`
Positive rounded-conversion test for `vcvta/vcvtn/vcvtp/vcvtm` families on half/single precision, with several `vpst` masks that mix `t` and `e`. It is valuable for studying how rounding-mode letters compose with predication letters.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-bad-1.s`
Negative fixed-point conversion test rejecting zero/out-of-range immediates, illegal IT predication, and unsupported 64-bit forms. This is the main reject-list for scaled `vcvt`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-bad-2.s`
Negative non-immediate `vcvt` corpus rejecting IT predication and unsupported 64-bit conversions. It specifically protects the plain typed conversion forms from overaccepting VFP-like combinations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-bad-3.s`
Reject-list for `vcvtt/vcvtb` half-selection forms, focused on illegal IT predication and bad float-width combinations. The study note is that these are VPST-predicate instructions, not IT-conditionable ones.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-bad-4.s`
Negative rounded-conversion test for `vcvta/vcvtn/vcvtp/vcvtm`, rejecting IT use and unsupported 64-bit type pairs. It exists because rounding-mode mnemonics add another parser branch that could accidentally accept old VFP spellings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-bad.s`
Aggregate reject-list spanning all `vcvt` families: scaled, unscaled, top/bottom, rounded, IT misuse, and unsupported 64-bit pairs. It serves as a broad regression net for the entire MVE conversion grammar.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvtne-it-bad.s`
Negative classic-IT test for scalar `vcvtne` forms on `s`/`d` registers written outside the required IT context. This guards scalar conversion predication rules distinct from MVE VPST rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvtne-it.s`
Positive classic-IT counterpart showing scalar `vcvtne` families inside `itt ne` blocks. The role is to lock in allowed Thumb IT usage for these scalar conversion aliases.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vddup-bad.s`
Reject-list for `vddup/vdwdup` using unsupported types, bad stride immediates, forbidden `sp/pc` operands, and illegal IT/VPST predication. It protects the indexed-duplication parser, where immediate step values are easy to overaccept.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vddup.s`
Positive `vddup/vidup` and `vdwdup/viwdup` coverage across legal unsigned widths, GPR bases, and power-of-two step immediates, with `vpst` examples. This file is the acceptance matrix for MVE induction-vector generation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vdup-bad.s`
Negative `vdup` corpus rejecting float/size-only forms, lane-source misuse, `sp/pc`, and IT/VPST mistakes. It separates MVE `vdup` from older Neon scalar-lane duplication syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vdup.s`
Positive MVE `vdup` test over widths 8/16/32, many GPR sources, and predicated `t/e` suffixes. It is the narrow acceptance definition for register-to-vector duplication.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-veor-bad.s`
Negative predication test for `veor`, mainly proving that IT-style conditioning is illegal while VPST `t/e` is the valid model. It is a small but important parser-separation test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-veor.s`
Positive `veor` coverage across typed aliases and plain form, plus predicated examples. It establishes that logical XOR accepts the same broad type alias surface as other MVE logic ops.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vfma-vfms-bad.s`
Negative test for vector FMA/FMS families, rejecting `sp/pc`, bad widths, unsupported scalar/vector combinations, and IT/VPST misuse. Because these mnemonics overlap scalar/VFP naming, the reject cases are important for disambiguation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vfma-vfms.s`
Positive coverage for `vfma` and `vfms` over `.f16/.f32`, with both `q,q,q` and `q,q,r` forms plus predicated variants. It shows that scalar GPR third operands are legal for these vector floating multiply-accumulate instructions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vfmas-bad.s`
Reject-list for scalar-accumulate `vfmas`, covering bad types, `sp/pc`, and illegal IT/VPST usage. This keeps the scalar-source version distinct from the full vector FMA/FMS family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vfmas.s`
Positive `vfmas` matrix for `.f16/.f32` over legal `q,q,r` signatures and predicated `t/e` examples. Its main value is pinning the accepted scalar third-operand form.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vhadd-vhsub-vrhadd-bad.s`
Negative corpus for `vhadd`, `vhsub`, and `vrhadd`, rejecting bad datatypes, forbidden scalar forms for `vrhadd`, `sp/pc`, and IT/VPST misuse. This file documents that not all three mnemonics share the same operand-space.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vhadd-vhsub-vrhadd.s`
Positive coverage for the half-add/half-sub/rounded-half-add family across signed/unsigned widths, with both vector and scalar-third-operand forms where allowed, plus predicate examples. It is the accepted grammar reference for this trio.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vhcadd-bad.s`
Negative test for `vhcadd`, rejecting wrong types, bad rotations, and illegal IT/VPST usage. Since `vhcadd` is complex-arithmetic-specific, the type and rotation constraints are the essential study points.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vhcadd.s`
Positive `vhcadd` coverage across `.s8/.s16` and specially handled `.s32` destination/source alias cases, with legal rotations and `vpst` examples. It mirrors `vcadd` but for halving-complex add.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vidup-bad.s`
Reject-list for `vidup/viwdup`, parallel to `vddup-bad.s`, focusing on unsupported types, illegal strides, bad registers, and invalid IT/VPST predication. It protects the induction-vector increment instruction family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vldr-bad-1.s`
Negative gather-load test for `vldrb/vldrh/vldrw/vldrd` using invalid type suffixes, bad base/index registers, illegal predication, and wrong scale modifiers. This file is essentially a grammar fuzzer for register-offset MVE loads.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vldr-bad-2.s`
Reject-list for q-base immediate-offset MVE loads, stressing invalid types, misalignment, out-of-range offsets, self-base restrictions, and predication misuse. It isolates the immediate-offset addressing form from the register-index form.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vldr-bad-3.s`
Large negative test for same-size and extending loads with plain GPR base plus signed immediates/writeback/post-index. It covers range, alignment, `sp/pc` restrictions, bad type aliases, and illegal predication; use it as the main “what must be rejected” reference for MVE load addressing.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vldr-vstr-bad.s`
Tiny negative file that intentionally omits brackets and addressing syntax for `vldrb/vldrh/vldrw/vstrb/vstrh/vstrw`. Its job is parser-hardening: prevent register forms from being accepted as if they were addressing modes.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmax-vmin-bad.s`
Reject-list for `vmax/vmin` with unsupported 64-bit and float forms and illegal IT/VPST predication. It shows these mnemonics are integer-only in MVE.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmax-vmin.s`
Positive `vmax/vmin` matrix over signed/unsigned 8/16/32-bit types with predicated examples. This is the acceptance file for MVE integer min/max.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxa-vmina-bad.s`
Negative accumulator-style max/min reducer test rejecting unsigned/float/64-bit types and IT/VPST misuse. It documents that `vmaxa/vmina` are signed-only vector reductions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxa-vmina.s`
Positive `vmaxa/vmina` coverage for `.s8/.s16/.s32` and `vpst` suffixes. Integration role is straightforward reducer acceptance coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxnm-vminnm-bad.s`
Reject-list for floating NaN-min/max, rejecting integer/64-bit forms and illegal predication. It proves these mnemonics belong only to the float domain.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxnm-vminnm.s`
Positive coverage for `vmaxnm/vminnm` and the reduction-like `vmaxnma/vminnma` over `.f16/.f32`, with `vpst` examples. It captures both ternary and binary floating NaN-aware max/min forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxnma-vminnma-bad.s`
Negative binary NaN-aware accumulator test rejecting bad types and illegal IT/VPST use. This file isolates the two-operand `...nma` forms from the ternary `...nm` forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxnma-vminnma.s`
Positive acceptance test for two-operand float `vmaxnma/vminnma` on `.f16/.f32`, plus predicate suffixes. It is the simplest spec for the reduction-accumulate variant.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxnmv-vminnmv-bad.s`
Negative scalar-reduction file for `vmaxnmv/vminnmv` and accumulating variants, rejecting bad types, bad destination registers, and illegal predication. This protects the float reduction-to-GPR families.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxnmv-vminnmv.s`
Positive reducer coverage for NaN-aware float max/min to GPRs, across `.f16/.f32` and both plain/accumulating forms with `vpst`. Study note: only normal GPRs are used as destinations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxv-vminv-bad.s`
Negative integer reducer test for `vmaxv/vminv` and accumulator variants, rejecting 64-bit/float mixes, bad result registers, and IT/VPST misuse. It complements the float-only `...nmv` family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmaxv-vminv.s`
Positive integer reduction coverage for max/min and accumulating max/min over legal widths and GPR destinations, with predicate examples. It defines the accepted reducer surface for signed/unsigned integer reductions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmla-bad.s`
Negative `vmla` file rejecting float-on-scalar-source forms, bad widths, vector-third-operand use, `sp/pc`, and illegal IT/VPST predication. This distinguishes MVE `vmla` from other vector multiply-accumulate families.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmla.s`
Positive `vmla` coverage across signed/unsigned and generic integer types using `q,q,r`, plus predicate examples and a raw `.inst` case showing ignored bit 12 decoding as `vmla.i8`. That final literal instruction is ABI-relevant because it checks disassembler/decoder normalization, not just parser spelling.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmladav-bad.s`
Reject-list for `vmladav/vmladava` and cross variants, focused on unsupported types and illegal IT/VPST predication. It protects scalar reduction multiply-accumulate decode rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmladav.s`
Positive coverage for reduction multiply-accumulate families over legal signed/unsigned widths, with GPR destinations and `q,q` sources plus predicate examples. Cross (`x`) variants are only present for signed data, which is the main study note.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlaldav-bad.s`
Negative long reduction multiply-accumulate test rejecting bad type widths, malformed operand counts, bad high/low GPR pairs, and illegal predication. This family is stricter because it writes a 64-bit result split across two GPRs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlaldav.s`
Positive long reduction coverage for `vmlaldav/vmlaldava` and signed cross variants, across legal GPR-pair destinations and `q,q` sources, with `vpst` examples. Its role is to lock in the four-operand scalar-result encoding grammar.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlalv-bad.s`
Negative test for `vmlalv/vmlalva`, rejecting unsupported types, malformed arities, nonexistent cross variants, and predication misuse. It defines the failure space for long vector multiply-accumulate reducers without the “d” variant.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlalv.s`
Positive acceptance file for `vmlalv/vmlalva` over signed/unsigned 16/32-bit data and legal GPR-pair destinations. There is duplicated emission in the macro body, so one study note is that the test intentionally tolerates repeated legal encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlas-bad.s`
Reject-list for `vmlas`, covering unsupported widths, float usage, `sp/pc`, and invalid predication. It pairs with `vmla-bad.s` to check the subtracting form separately.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlas.s`
Positive `vmlas` matrix across signed/unsigned/generic integer types with `q,q,r` operands, predicate examples, and a raw `.inst` literal mirroring the `vmla` decode test. It verifies both parser acceptance and instruction-bit canonicalization.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlav-bad.s`
Negative reduction multiply-accumulate file for `vmlav/vmlava`, rejecting unsupported types, disallowed cross variants, and predication misuse. It documents that only the non-cross plain/accumulating reducers are legal here.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlav.s`
Positive scalar-reduction `vmlav/vmlava` coverage across signed/unsigned widths with legal GPR destinations and `q,q` inputs, plus `vpst`. This is the accepted grammar source for the non-long reduction family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlsdav-bad.s`
Reject-list for signed subtractive reduction multiply-accumulate families, including illegal unsigned usage and IT/VPST errors. It targets only signed data and cross-variant legality.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlsdav.s`
Positive `vmlsdav/vmlsdava` and cross variants over `.s8/.s16/.s32`, with GPR destinations and predicate examples. The file defines that this whole family is signed-only.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlsldav-bad.s`
Negative long subtractive reduction test rejecting unsigned usage, bad register pairs, malformed arities, and illegal predication. Like other `...ld...` families, it stresses the split 64-bit result signature.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmlsldav.s`
Positive long subtractive reduction coverage for `vmlsldav/vmlsldava` and cross variants over signed 16/32-bit data, with valid GPR-pair outputs and `vpst`. It is the main acceptance file for this long-result subtractive family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmov-1.s`
Broad positive `vmov` coverage for scalar-VFP transfers, dual-register moves with `d`/`s` pairings, element insert/extract between `q` lanes and GPRs, logical-immediate forms, and vector-register copies. This file is a dense parser/encoder smoke test for many `vmov` spellings; the lane-index loops are the key symbols.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmov-2.s`
Extends `vmov-1.s` with typed scalar float aliases (`vmov.f16`, `vmov.f32`) and immediate floating constants, while retaining the broad lane/register transfer coverage. It integrates float-immediate parsing into the MVE/Neon `vmov` path.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmov-3.s`
Specialized positive coverage for paired-lane `vmov` forms that move two scalar registers to/from specific `q` lane pairs like `q1[2], q1[0]` and `q1[3], q1[1]`. This file exists because these signatures are unusual and alias-sensitive; study it for lane-pair legal patterns.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmov-bad-1.s`
Negative lane `vmov` corpus rejecting `sp/pc`, bad sizes, out-of-range indices, and illegal `vpst`/IT predication. It documents the exact lane index bounds for `.8/.16/.32` and that these are VPST-predicate instructions, not IT instructions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmov-bad-2.s`
Reject-list for paired-lane/scalar `vmov` forms with forbidden `sp/pc` use in either direction. It complements `mve-vmov-3.s` by pinning register-class restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmov-vmvn-vorr-vbic.s`
Raw `.inst` decode test for ambiguous encodings across `VMOV`, `VMVN`, `VORR`, and `VBIC`, with comments naming the expected mnemonic reinterpretation. Its role is less about parsing source syntax and more about encoder/decoder canonicalization of modified-immediate encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmul-bad-1.s`
Negative vector multiply test rejecting float/vector and float/scalar forms, 64-bit types, `sp/pc`, and IT/VPST misuse. It shows MVE `vmul` supports both vector and scalar third operands, but only for certain types.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmul-bad-2.s`
Second `vmul` reject-list emphasizing float restrictions, bad predication, and illegal register classes. Together the two bad files cover both integer and floating acceptance boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmul.s`
Positive `vmul` matrix across `i8/i16/i32/f16/f32`, with both `q,q,q` and `q,q,r` forms plus `vpst` examples. It defines the legal operand-shape/type space for vector multiply.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmulh-bad.s`
Reject-list for `vmulh/vrmulh`, disallowing float, generic integer, and 64-bit forms plus IT/VPST misuse. It shows these high-half multiply instructions are only valid on signed/unsigned integer element types.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmulh.s`
Positive `vmulh/vrmulh` coverage over signed/unsigned 8/16/32-bit types with predicated variants. The file is a straightforward acceptance matrix for high-half multiplication.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmullbt-bad.s`
Negative widening multiply bottom/top test rejecting bad result widths, unsupported float types, destructive aliasing in `.s32`, and illegal predication. This file is important because `vmullb/vmullt` have stricter destination/source overlap rules than ordinary ternary vector ops.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmullbt.s`
Positive widening multiply coverage for bottom/top halves over many integer/polynomial types, with helper macros to exclude illegal aliasing for `.s32/.u32`, plus predicated `b/t` forms. Study note: the destination-aware helper macros encode real architectural overlap constraints.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmvn-bad.s`
Negative `vmvn` test rejecting `d`-register operands, bad immediates, and illegal IT/VPST predication. It is the reject counterpart to logical-not immediate/vector forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmvn.s`
Positive `vmvn` coverage across vector-vector copies and several legal modified-immediate patterns, including cases that effectively become `vmov`. Predicate examples are included; this is also useful for studying modified-immediate equivalence classes.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vorn-bad.s`
Reject-list for `vorn`, covering illegal IT conditioning, bad immediate types, and constants that should not encode. It protects the inverse-OR immediate/vector parser path.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vorn.s`
Positive `vorn` matrix across typed aliases, vector and immediate forms, and predicated examples. Like `vand/vbic/vorr/vmvn`, it mainly validates modified-immediate encoding acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vorr-bad.s`
Negative `vorr` coverage rejecting IT conditioning and bad immediate encodings/types. It complements the other MVE logical-immediate reject files.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vorr.s`
Positive `vorr` coverage across typed vector forms and several legal immediate encodings, with `vpst` examples. It is the acceptance reference for OR with both vector and constant operands.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpnot-bad.s`
Tiny reject-list proving `vpnot` cannot be IT-conditioned and must use VPST predication if predicated at all. The file specifically stresses duplicate/illegal condition-suffix usage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpnot.s`
Minimal positive `vpnot` acceptance test with plain, `t`, and `e` predicated forms. It exists solely to pin down valid VPST interaction.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpsel-bad.s`
Negative predication test for `vpsel`, rejecting IT conditioning and malformed `vpst` usage. This is useful because `vpsel` is itself predicate-related and thus parser-special.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpsel.s`
Positive `vpsel` coverage across untyped and typed variants with `vpste` examples. It defines accepted ternary select syntax under MVE predication.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpst-bad.s`
Negative meta-test for the VPST/IT machinery itself: mismatched `vpst` masks, predicated instructions without a controlling VPST, IT blocks around wrong instruction classes, and non-MVE instructions under VPST. This is a high-value parser-state test because it targets control-flow of the assembler’s predicate context rather than any single opcode.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpt-bad-1.s`
Reject-list for integer-style `vpt`, covering bad operand types, `sp`, illegal IT wrapping, malformed `vpteq/vptt`, and inconsistent following predicated instructions. It stress-tests the assembler’s state machine for vector predicate-then blocks.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpt-bad-2.s`
Floating-point counterpart to the previous file, rejecting bad float widths, `sp`, illegal IT use, and malformed `vpt`/`vpst` interactions. The pair isolates type-specific predicate-compare rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpt.s`
Comprehensive positive `vpt` coverage generated by macros for 1- to 4-instruction masks, across float, integer, signed, and unsigned compare domains and both `q,q` and `q,r` operands. This is the main executable spec for MVE predicate block syntax and mask expansion.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqabsneg-bad.s`
Negative test for saturating absolute/negate, rejecting unsigned and 64-bit forms plus illegal IT/VPST predication. It documents that these are signed-only unary vector operations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqabsneg.s`
Positive `vqabs/vqneg` coverage for `.s8/.s16/.s32` with simple and predicated forms. It is the acceptance matrix for the saturating unary family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqaddsub-bad.s`
Reject-list for saturating add/sub, covering float/64-bit misuse, bad scalar operands, `sp/pc`, and illegal predication. This parallels the non-saturating add/sub bad files but with narrower legal type rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqaddsub.s`
Positive saturating add/sub matrix across signed/unsigned 8/16/32-bit types, both vector and scalar-third-operand forms, and predicate examples. It is the legal-syntax reference for this family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmladh-bad.s`
Negative test for `vqdmladh/vqdmladhx/vqrdmladh/vqrdmladhx`, rejecting unsigned/64-bit forms and illegal predication. These are complex/doubling multiply-add half instructions with strict signed-only semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmladh.s`
Positive coverage for the four `...mladh...` families over `.s8/.s16` and carefully curated `.s32` alias patterns, with predicate examples and a few explicit self/overlap cases at the end. The file is especially valuable for understanding which `.s32` overlaps are legal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmlah-bad.s`
Very small reject-list showing that `vqdmlah/vqrdmlah` do not accept unsigned datatypes. It exists to pin type checking for scalar-third-operand doubling multiply-add high.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmlah.s`
Positive `vqdmlah/vqrdmlah` matrix over signed 8/16/32-bit data with `q,q,r` signatures and predicate examples. This is the acceptance file for the non-subtractive high-half scalar-source family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmlash-bad.s`
Small reject-list proving `vqdmlash/vqrdmlash` are signed-only. It separates subtractive high-half type checks from the additive family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmlash.s`
Positive signed-only coverage for `vqdmlash/vqrdmlash` over 8/16/32-bit data with `q,q,r` operands and predicate examples. It is structurally parallel to `mve-vqdmlah.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmlsdh-bad.s`
Reject-list for `vqdmlsdh` and rounded/cross variants, rejecting unsigned/64-bit forms and illegal predication. This is the subtractive complex-half counterpart to `mve-vqdmladh-bad.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmlsdh.s`
Positive coverage for `vqdmlsdh/vqdmlsdhx/vqrdmlsdh/vqrdmlsdhx` over `.s8/.s16` and constrained `.s32` alias patterns, with predicate examples and explicit overlap cases. Use it to study legal `.s32` destination/source relationships.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmulh-bad.s`
Negative test for `vqdmulh/vqrdmulh`, rejecting unsigned/64-bit forms, `sp/pc`, and IT/VPST misuse in both vector and scalar-third-operand shapes. It pins the signed-only saturating doubling multiply-high rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmulh.s`
Positive `vqdmulh/vqrdmulh` matrix across `.s8/.s16/.s32` for both `q,q,q` and `q,q,r` forms with predicate examples. It is the acceptance reference for saturating doubling multiply-high.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmull-bad.s`
Reject-list for widening saturating doubling multiply top/bottom forms, stressing type legality, aliasing, `sp/pc`, and illegal predication. Like `vmullb/vmullt`, these encodings have sensitive overlap rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqdmull.s`
Positive `vqdmullt/vqdmullb` coverage over `.s16` and `.s32`, with destination-aware source exclusions encoded by macro structure and predicated examples. It defines accepted widening saturating multiply syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqmovn-bad.s`
Negative narrowing move test for `vqmovnt/vqmovnb/vqmovunt/vqmovunb`, rejecting wrong input types and IT/VPST misuse. It documents which signed/unsigned narrowing combinations are architecturally meaningful.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqmovn.s`
Positive coverage for signed/unsigned narrowing and unsigned-from-signed narrowing across 16- and 32-bit source types, with predicate examples. It is the legal-syntax reference for saturating narrowing moves.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqrshl-bad.s`
Reject-list for vector/scalar rounding saturating shift-left `vqrshl`, covering bad types, bad arities, `sp/pc`, and illegal predication. It separates legal vector-shift and scalar-shift forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqrshl.s`
Positive `vqrshl` matrix across signed/unsigned widths, both `q,q,q` and `q,r` forms, with predicate examples. It defines the accepted saturating rounded variable-shift grammar.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqrshrn-bad.s`
Negative narrowing rounded shift test rejecting unsupported types, bad immediates, and illegal predication across signed and unsigned-output forms. The immediate ranges are the key validation target.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqrshrn.s`
Positive `vqrshrnt/vqrshrnb` and unsigned-output counterparts over 16- and 32-bit sources, sweeping many legal immediate values and including `vpst` examples. It is the acceptance matrix for saturating rounded narrowing shifts.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqshl-bad.s`
Reject-list for saturating shift left, rejecting bad types, out-of-range immediates, illegal scalar/register forms, and predication errors. It covers both immediate, register, and vector-count variants in one file.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqshl.s`
Positive `vqshl` and `vqshlu` coverage across signed/unsigned widths, with scalar-count, vector-count, and immediate-count forms plus `vpst` examples. This is the main reference for legal saturating shift-left syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vqshrn.s`
Positive, older-style targeted test for `vqshrnb/vqshrnt` and `vqshrunb/vqshrunt` with a few representative immediates and register combinations. Compared with `mve-vqrshrn.s`, it is narrower and emphasizes baseline narrowing-shift encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrev-bad.s`
Negative reverse-lane test for `vrev16/vrev32/vrev64`, rejecting unsupported width/suffix combinations and illegal IT/VPST predication. It documents the allowed width mapping for each reverse mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrev.s`
Positive reverse-lane coverage using broad `q` combinations for `vrev16.8`, `vrev32.{8,16}`, and destination-aware `vrev64.{8,16,32}`, plus predicate examples. The split macro structure shows that `vrev64` has destination/source overlap constraints.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrint-bad.s`
Reject-list for floating rounding instructions `vrint{n,x,a,z,m,p}`, rejecting integer/64-bit forms and IT/VPST misuse. This is a float-only unary family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrint.s`
Positive coverage for all `vrint*` modes across `.f16/.f32`, wide `q` combinations, and predicate examples. It is the accepted syntax matrix for floating rounding operations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrmlaldavh-bad.s`
Large reject-list for `vrmlaldavh`-family and related long/half multiply-accumulate and subtractive reducers, stressing type legality, bad GPR-pair choices, `sp/pc`, and illegal predication. These are complex scalar-result instructions with many easily confused variants, so this file serves as the main negative oracle.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrmlaldavh.s`
Positive acceptance matrix for `vrmlaldavh/vrmlaldavha/vrmlalvh/vrmlalvha` and subtractive counterparts, including signed and unsigned cases where permitted, legal GPR-pair outputs, and `vpst` examples. It is the best source for understanding which variants have `x` forms and which support `.u32`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrshl-bad.s`
Reject-list for rounded variable shift `vrshl`, covering generic integer misuse, bad widths, `sp/pc`, and illegal predication. It parallels `vqrshl-bad.s` without saturation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrshl.s`
Positive `vrshl` matrix across signed/unsigned widths with both vector-count and scalar-count forms plus predicate examples. It defines the non-saturating rounded variable-shift acceptance space.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsbc-bad.s`
Negative test for `vsbc/vsbci`, showing only `.i32` is valid and that IT conditioning is illegal while VPST has stricter rules. This keeps subtract-with-carry mnemonics from overaccepting like general arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsbc.s`
Positive `.i32` `vsbc/vsbci` coverage across many `q` registers and predicated `t/e` forms. It is a focused acceptance test for the carry-chain subtract family.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshl-bad.s`
Reject-list for non-saturating shift-left, rejecting generic integer widths, out-of-range immediates, bad scalar/register forms, `sp/pc`, and predication misuse. It covers immediate, scalar-count, and vector-count variants.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshl.s`
Positive `vshl` coverage for immediate counts, vector counts, and scalar counts across signed/unsigned/generic integer widths, with predicate examples. It is the main acceptance reference for non-saturating left shifts.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshlc-bad.s`
Negative `vshlc` file rejecting zero/out-of-range immediates, `sp/pc`, and illegal IT/VPST conditioning. This instruction has a very narrow scalar-GPR signature, so the file mostly protects operand-class checks.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshlc.s`
Positive `vshlc` matrix over legal `q` destinations, GPR carry registers, and immediate counts up to `#32`, with predicated examples. It is the acceptance spec for carry-involved shift-with-carry.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshll-bad.s`
Negative widening shift-left top/bottom test rejecting bad types and out-of-range immediates, plus illegal predication. It ensures the top/bottom widening shift family does not accept generic or 32-bit source widths.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshll.s`
Positive `vshllt/vshllb` coverage over signed/unsigned 8- and 16-bit sources with many legal immediates and predicate examples. It defines the accepted widening left-shift syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshr-bad.s`
Reject-list for immediate right shifts `vshr/vrshr`, covering bad types, oversized shifts, and illegal IT/VPST predication. It is the non-narrowing counterpart to the `vshrn` reject files.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshr.s`
Positive immediate right-shift matrix for `vshr/vrshr` across signed/unsigned 8/16/32-bit types and many legal immediate values, with predicate examples. It defines the allowed shift-count ranges.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshrn-bad.s`
Negative narrowing right-shift test rejecting `.i64`, zero/out-of-range immediates, and illegal predication for `vshrnt/vshrnb/vrshrnt/vrshrnb`. It targets the narrowing encodings specifically.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshrn.s`
Positive narrowing right-shift matrix across 16- and 32-bit source types, many legal immediates, and predicate examples for both rounded and non-rounded variants. It is the acceptance reference for non-saturating narrowing shifts.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsli-bad.s`
Reject-list for `vsli`, rejecting `.64`, oversize shift counts, and illegal IT/VPST use. It exists because the insert-left immediate family has a different legal immediate domain from plain shifts.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsli.s`
Positive `vsli` matrix over `.8/.16/.32` and many immediate counts, with predicate examples. It is the accepted grammar for shift-left-insert.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsri-bad.s`
Negative `vsri` corpus rejecting `.64`, zero/out-of-range counts, and illegal IT/VPST use. This is the right-insert counterpart to `vsli-bad.s`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsri.s`
Positive `vsri` matrix over `.8/.16/.32` and legal immediate counts, with predicate examples. It defines the accepted shift-right-insert syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstld-bad.s`
Very large reject-list for interleaved load/store `vld2/vld4/vst2/vst4` and part-select forms `vld20..vld43/vst20..vst43`, covering bad register lists, wrong list lengths/order, illegal bases/writeback, unsupported sizes, and predication misuse. This is a critical grammar-hardening file for some of the most complex MVE memory syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstld.s`
Positive companion for interleaved `vst2/vld2/vst4/vld4` part-select syntax, generated over contiguous `q` list windows, sizes `.8/.16/.32`, and both plain and writeback base registers. The macros show the required contiguity and legal list lengths.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstr-bad-1.s`
Negative gather/store test for `vstrb/vstrh/vstrw/vstrd`, rejecting extending-type spellings, bad bases/indexes, illegal predication, and wrong scale modifiers. It mirrors `mve-vldr-bad-1.s` but for stores.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstr-bad-2.s`
Reject-list for q-base immediate-offset store forms, focused on bad types, alignment, offset ranges, and predication misuse for `vstrw/vstrd`. It isolates the q-base addressing mode.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstr-bad-3.s`
Large negative file for plain GPR-base store addressing, covering range, alignment, writeback/post-index legality, `sp/pc` restrictions, bad type aliases, and illegal predication. It is the main reject oracle for same-size MVE stores.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstrldr-1.s`
Positive register-indexed load/store test for `vstrb/h/w/d` and `vldrb/h/w/d`, using macros over `q` registers, GPR bases, vector indices, and proper `uxtw` scaling, plus predicate examples. It is the acceptance reference for MVE gather/scatter addressing with vector offsets.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstrldr-2.s`
Positive q-base immediate-offset load/store coverage for `vstrw/vstrd` and `vldrw/vldrd`, sweeping many in-range offsets with positive/negative and writeback forms, plus predicate examples. This file defines the accepted immediate-offset domain for q-base memory ops.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstrldr-3.s`
Positive GPR-base immediate-offset load/store coverage for extending byte/halfword forms and same-size byte/halfword/word forms, with pre/post-index and writeback variants. It is the most complete acceptance matrix for classic base-plus-immediate MVE addressing.

## `sources/binutils-gdb/gas/testsuite/gas/arm/mvefp-ext.s`
Minimal feature-gate test for `.arch_extension mve.fp`, assembling `vshlc` in Thumb mode. It checks that the floating MVE extension directive activates the broader MVE parser state as expected.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-addressing-bad.s`
Negative Neon addressing and shift-immediate corpus covering malformed `VLD1/VST1` addressing, illegal `PC` bases, bad element-structure syntax, invalid Q-register uses, and out-of-range immediate shifts for `VSHL/VQSHL/VQSHLU`. It hardens older Neon/VFP parser paths separate from MVE.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-cond-bad-inc.s`
Shared include file for illegal conditional Neon-in-IT testing under ARMv7-A with `.fpu neon`, parameterized by enclosing ARM/Thumb mode. It targets the tricky instructions overlapping VFP syntax (`vmov`, `vcvt`, scalar/vector dyadic and monadic ops), and the study note is that only a few specific Neon forms may legally be conditionally encoded.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-cond-bad.s`
ARM-mode wrapper around `neon-cond-bad-inc.s`. Its only dependency is the included file; integration-wise it makes the same reject corpus run under `.arm`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-cond-bad_t2.s`
Thumb-mode wrapper around `neon-cond-bad-inc.s`. It exists so the identical illegal-conditional corpus is checked under Thumb2 parsing rules as well.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-cond.s`
Positive Neon conditional compilation test in ARM mode, using condition codes on a handful of legal `vldr/vmov` forms. This is the acceptance counterpart to the bad conditional files and shows which conditional Neon spellings still encode.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-const.s`
Large positive constant-parsing test for `vmov.f32` immediate encodings, covering the full legal modified-float immediate space, including negative zero and negative values, plus one `vmov.i64` all-ones case. This is primarily an encoder test: it ensures the assembler’s constant recognizer maps only the architecturally encodable float literals.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-cov.s`
Broad Neon opcode coverage generator using many macros to exercise arithmetic, logic, compare, shift, convert, move, long/wide/narrow operations, table lookups, and scalar-lane forms over representative registers. Its role is wide acceptance smoke coverage rather than edge-case diagnosis; study it as a catalogue of supported Neon spellings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-fma-cov.s`
Small Neon FMA coverage file testing `vfma` and `vfms` on `.f32` for both `q` and `d` registers. It supplements the broader Neon coverage with the dedicated fused-multiply-add encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-ldst-align-bad.s`
Tiny negative test for illegal alignment qualifiers on `vld1.8` with `d` and `q` registers. It exists to ensure alignment suffix validation rejects impossible values.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-ldst-es-bad.s`
Reject-list for Neon element/structure loads and stores using illegal `.64` element specifiers and malformed register-list shapes. It guards the complicated element-structure load/store grammar.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-ldst-es.s`
Positive Neon element/structure load/store test with varied list lengths, element insert/extract forms, alignments, writeback/register post-index, and table lookup examples. It is the acceptance matrix for one of Neon’s most syntax-heavy areas.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-ldst-rm.s`
Positive test for Neon register-list memory ops (`vldm/vstm`) and single-register `vldr/vstr` with multiple addressing modes and label references. It validates list parsing, IA/DB/writeback modes, and literal-address loads.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-logic.s`
Compact positive file showing accepted omitted-operand and immediate forms for `vorr` on `q` and `d` registers. Its study value is mainly in alias behavior: two-operand and three-operand spellings both parse.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-omit.s`
Positive regression test for omitted optional arguments across many Neon mnemonics, followed by explicit three-argument forms and a couple of `vmov` lane aliases. It exists because omitted-operand parsing previously caused crashes or misparses; use it to understand default-operand insertion rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-psyn.s`
Positive test for Neon register synonyms via `.qn` and `.dn`, including typed aliases, lane aliases, and their use across arithmetic, moves, loads, and tables. Integration-wise this validates the assembler’s pseudo-register symbol machinery rather than core opcode semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-suffix-bad.s`
Reject-list for bad suffix parsing on scalar ARM/VFP/Neon instructions, including malformed `bf16` suffix spellings under ARMv8.6-A SIMD. It is a parser robustness file: bad tokens, spacing, and numeric suffix corruption must be rejected cleanly.

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-vmov-bad.s`
Single-case negative test ensuring `vmov Q0, d0` is rejected. Its role is to pin register-class compatibility for Neon `vmov`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/noarm.s`
Mode-switch sanity test using `.arch` changes plus `.thumb`/`.arm` transitions around `nop` and `movw`. It verifies that architecture/mode state updates happen incrementally and that instructions legal in one mode remain validated correctly after switching.

## `sources/binutils-gdb/gas/testsuite/gas/arm/nomapping.s`
Test for mapping-symbol handling in mixed ARM/Thumb/data sections, including obsolete ARMCC-style mapping names like `$m`, `$f`, `$p`. Its role is linker/ELF-tooling-adjacent: GAS must manage or ignore mapping symbols consistently without confusing them for user code labels.

## `sources/binutils-gdb/gas/testsuite/gas/arm/nop-asm.s`
Minimal acceptance test for plain `nop`. It exists mostly as a baseline parser/encoding smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/nops.s`
Raw `.inst` test for specific ARM encodings that should decode as different nop-like instructions or accepted instructions. This is decoder-facing rather than parser-facing.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv2.s`
Constructs a `.note.gnu.arm.ident` note payload naming `armv2`. It is ELF metadata tooling coverage, checking note-section contents and alignment rather than instruction parsing.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv2a.s`
Same `.note.gnu.arm.ident` construction for `armv2a`. It helps ensure note-string variants are preserved exactly.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv3.s`
ELF note payload test for `armv3`. The interesting fields are the note lengths and aligned strings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv3m.s`
ELF note payload test for `armv3M`, including uppercase `M` in the string. This is a string-exactness regression check.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv4.s`
ELF note payload construction for `armv4`. Same integration role as the other note tests.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv4t.s`
ELF note payload construction for `armv4t`. The string length differs from `armv4`, so it also exercises size field correctness.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv5.s`
ELF note payload construction for `armv5`. This is pure metadata coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv5t.s`
ELF note payload construction for `armv5t`. It continues the note-string coverage set.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-armv5te.s`
ELF note payload construction for `armv5te`, with a longer string. Useful for checking size/alignment fields against longer names.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-iwmmxt.s`
ELF note payload for `iWMMXt`. This broadens note coverage beyond plain ARM architecture names.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-iwmmxt2.s`
ELF note payload for `iWMMXt2`. It complements the previous file by testing another extension string.

## `sources/binutils-gdb/gas/testsuite/gas/arm/note-march-xscale.s`
ELF note payload for `XScale`. This completes the note-string coverage set with a CPU-family style name.

## `sources/binutils-gdb/gas/testsuite/gas/arm/offset-1.s`
Parser/relocation test for `#-0` versus `#0` in load/store offsets, including pre/post-index and writeback forms for `ldr/ldrh`. It exists because signed-zero formatting can affect canonicalization or relocation emission.

## `sources/binutils-gdb/gas/testsuite/gas/arm/offset.s`
Relocation-resolution test ensuring an `OFFSET_IMM` relocation against a same-section global symbol (`foo`) is resolved by the assembler. Integration-wise this is a local-symbol/relocation folding check rather than an instruction syntax test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/org-neg.s`
Negative assembler-directive test: `.=-1` should be rejected as an invalid location-counter move before `nop`. It is a pure directive semantics check.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pic.s`
ARM ELF PIC relocation test using `PLT`, `GOT`, `GOTOFF`, `TARGET1`, `SBREL`, and `TARGET2` relocation syntaxes in `.word` data and a `bl`. Its role is relocation parser/encoder coverage for position-independent code.

## `sources/binutils-gdb/gas/testsuite/gas/arm/plt-1.s`
Thumb PLT-branch test with `b`, `b.w`, and `b.n` to both `symbol(PLT)` and plain symbols across two functions. It validates relocation selection and range/form handling for PLT-targeted branches in Thumb.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr12198-1.s`
Regression test for PR12198: a small Thumb function containing `svc 0xab` followed by `bx lr`. Its likely goal is ensuring `svc` alone does not break function-type or mapping-symbol handling.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr12198-2.s`
Variant of the previous regression with an added `dsb` between `svc` and `bx lr`. This checks the same issue across a slightly longer instruction sequence.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr18256.s`
Single-line regression test using `LDC p0, c0, =.`. It targets literal-pool or expression parsing for coprocessor load pseudo-syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr18347.s`
Regression test for warning behavior around malformed `LDR =garbage` without a destination register, ensuring the warning is emitted once and not spuriously triggered by `.set/.equiv/.eqv/.equ` symbols named after ARM mnemonics. This is a parser diagnostics test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr20068.s`
Literal-pool regression for `LDR =imm` and `FLDD D9, =const`, finalized by `.ltorg`. It checks literal generation and placement, especially for floating-point constants.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr20429.s`
Negative regression file for `vpush/vpop` accepting too many registers in `d` and `q` ranges. It exists because GAS previously failed to diagnose register-list sizes greater than 16 architectural registers worth of payload.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr21458.s`
Mixed ARM/Thumb interworking regression that uses `ADR/ADRL` to fetch Thumb and ARM function addresses, then `BLX` via registers. It tests that symbol types and mode bits are propagated correctly through address materialization across mode switches.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr22773.s`
Thumb immediate-encoding regression for `orr r1, #12800` versus unencodable `orr r1, #12801`. The purpose is to ensure GAS does not silently rewrite an invalid immediate form into a different instruction like `mov`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr24753.s`
Section-layout regression with `.text`, an extra executable `.text2`, and large `.bss` padding. It likely checks range/accounting issues when multiple code sections and large BSS exist in one object.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr24907.s`
Thumb branch/regression file with `bl`, `b.n`, and nearby labels/functions. It likely targets branch relaxation or symbol-resolution correctness when calls and local labels are interleaved.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr24991.s`
Single Thumb conditional branch with a very large `.+ offset` target expression. This is a branch-range/diagnostic regression test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr25235.s`
Mixed Thumb/ARM symbol-address regression using `adr` to reference Thumb and ARM functions from Thumb code, with one symbol later defined in ARM mode. It checks that address materialization and symbol typing remain correct across mode transitions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr26858.s`
ARMv8-R regression showing scalar VFP multiply/accumulate (`vmul.f32`, `vmla.f32`) under `.fpu fpv5-sp-d16`. It likely verifies that these instructions remain accepted for this architecture/FPU combination.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr27411.s`
Thumb regression for narrow and wide `add/sub/lsl` forms, including `sp` as an operand. It targets instruction selection/validation around `.n` and `.w` suffixes, especially cases where one width is legal and the other is not.
