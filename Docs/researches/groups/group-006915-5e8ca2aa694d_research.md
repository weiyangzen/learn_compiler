## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_alu.s`
MC round-trip test for Hexagon XTYPE/ALU encodings, covering scalar, doubleword, halfword, vector, saturating, rounding, and accumulate forms. Important structure is the `# RUN: llvm-mc ... | llvm-objdump ... | FileCheck` pipeline plus byte-accurate `# CHECK` lines keyed to PRM 11.10.1 mnemonics like `add`, `abs`, `round`, `vavg*`, `vmax*`, `vsub*`; it depends on Hexagon assembler/disassembler support and integrates as broad opcode regression coverage. Main risk is brittle maintenance and silent gaps despite breadth; study it by grouping suffix semantics such as `:sat`, `:rnd`, `:crnd`, `:raw:hi/lo`, and scalar vs vector families.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_bit.s`
Regression test for Hexagon XTYPE/BIT instruction encoding/printing. Key symbols are count/bitfield ops like `clb`, `normamt`, `extract[u]`, `insert`, `brev`, `setbit/clrbit/togglebit`, `bitsplit`, and `tableidx*`; it depends on the same MC + objdump + FileCheck pipeline and validates both immediate and register forms. Risk is that dense opcode tables are easy to extend incompletely; study by separating count, extract/insert, bit-twiddling, and table-index subgroups.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_complex.s`
Covers XTYPE/COMPLEX encodings for complex arithmetic and vector complex DSP forms. Important forms are `cmpy`, `cmpyi/r`, `vxaddsub*`, `vrcmpys`, `vcrotate`, `vconj`, and rotate/reduce variants with `:sat`, `:rnd`, `:<<1`, `:raw:{hi,lo}`; it integrates as MC regression coverage for tricky packed-DSP syntax. Risk is high semantic density in suffix combinations; study by tracking scalar complex multiply, pack/round outputs, then vector/reduce families.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_fp.s`
Tests XTYPE/FP scalar and double floating-point instruction assembly/disassembly. Key coverage includes `sfadd/sfsub/sfmpy`, `dfcmp*`, `sfclass/dfclass`, integer/FP conversion families, `sfmake/dfmake`, reciprocal approximations, and fixup helpers like `sffixup*`; dependencies are Hexagon FP ISA support plus FileCheck byte matching. Risk is that conversions and chop/round modes are easy to regress subtly; study by classifying compare/classify, convert-to-FP, convert-from-FP, arithmetic, and helper instructions.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_mpy.s`
Large XTYPE/MPY coverage file for scalar, halfword, vector, reduce, polynomial, and accumulate multiply forms. Important symbols are `mpyi`, `mpy/mpyu/mpysu`, `vmpy*`, `vdmpy`, `vrmpy*`, `vtmpy`, `pmpyw`, `vpmpyh`, with many pack/round/sat/accumulate spellings; it is core MC regression coverage for one of the densest Hexagon opcode classes. Risk is combinatorial explosion and typo-prone expected encodings; study in layers: scalar low/high/full result, halfword signed/unsigned, then vector and reduce families.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_perm.s`
Exercises XTYPE/PERM encodings for saturation, pack/unpack, shuffle, splice, splat, sign/zero extend, and CABAC decode. Key mnemonics include `sat*`, `swiz`, `valignb`, `vspliceb`, `vrndwh`, `vsath*`, `shuffe/o*`, `vsplat*`, `vsxt*`, `vtrun*`, and `vzxt*`; it depends on packet-aware Hexagon MC parsing and integrates as permutation/pathological-dataflow coverage. Risk is confusing packed-result widths; study by separating scalar saturation, vector pack/saturate, shuffle/splice, and extend/truncate groups.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_pred.s`
Validates XTYPE/PRED predicate-producing instructions and predicate/register transfer syntax. Important coverage includes `boundscheck`, scalar/vector compares, `bitsset/bitsclr`, `tstbit`, `mask(p3)`, `vitpack`, and `vmux`; dependencies are Hexagon predicate register parsing and packet legality in MC. Risk is duplicated-looking compare blocks obscuring intent; study by distinguishing predicate producers, predicate transfer, and vector compare/mux behavior.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_shift.s`
Round-trip test for XTYPE/SHIFT scalar and vector shift/rotate-like forms with immediate and register operands. Key forms are `asr/lsr/asl/lsl`, logical/accumulate fused shift patterns, `addasl`, rounded/saturating shifts, and vector `vasr/vasl/vlsr/vlsl` plus pack forms; it integrates as coverage for many operand-shape variants. Risk is dense suffix and packet-form combinations; study by immediate vs register shifts first, then vector halfword/word forms.

## `sources/llvm-project/llvm/test/MC/Hexagon/inval_immed.s`
Negative parser test ensuring `mpyi` rejects an invalid immediate token `#m9`. It depends on `not llvm-mc` and stderr `FileCheck`, integrating as operand-validation coverage rather than encoding coverage. Risk is narrow scope, but it is useful as a sentinel for malformed immediate parsing.

## `sources/llvm-project/llvm/test/MC/Hexagon/jumpdoublepound.s`
Checks that `jump ##label` and predicated compare-new jump forms encode/print correctly with double-pound syntax. Important constructs are a plain predicated jump and a packet using `r5.new` in `cmp.gtu`; it depends on label resolution and packet/new-value handling in MC/disassembler. Risk is that only a tiny subset of jump syntax is exercised; study it as a relocation/pretty-print sanity check.

## `sources/llvm-project/llvm/test/MC/Hexagon/labels.s`
Parser/printer test for edge-case label names and label-plus-instruction syntax. Important cases are labels named like registers (`r1:`), numeric local labels (`1:` with `1b`), and a packeted loop label ending in `: endloop0`; it integrates as syntax robustness coverage. Risk is ambiguity between label and register tokens, which is exactly what the file guards against.

## `sources/llvm-project/llvm/test/MC/Hexagon/lcomm.s`
Object/symbol-table test for `.lcomm` placement into size-specific small BSS sections `.sbss.{1,2,4,8}`. Important configuration is `llvm-objdump -t`, four `.lcomm` directives, and later `##dst*@PCREL` references that force symbol materialization; it depends on ELF section selection logic. Risk is target-specific section naming churn; study it as a linker-facing storage/layout test, not an instruction test.

## `sources/llvm-project/llvm/test/MC/Hexagon/lit.local.cfg`
Tiny Lit gate that marks the directory unsupported unless `Hexagon` is in `config.root.targets`. Its only dependency is Lit’s `config` object, and it integrates by pruning the entire Hexagon MC suite on unsupported builds. Risk is negligible; study it as the target-availability switch for this subtree.

## `sources/llvm-project/llvm/test/MC/Hexagon/load-GPRel.s`
Encoding test for GP-relative loads and the shorthand where bare immediates print as `gp+#...`. Key symbols are `memb/memh/memuh/memub/memw/memd` in both explicit `gp+` and implicit forms, checked with `--no-print-imm-hex`; it integrates as parser+printer normalization coverage. Risk is formatter dependence on disassembler spelling; study by comparing each explicit vs implicit pair.

## `sources/llvm-project/llvm/test/MC/Hexagon/missing_label.s`
Confirms local labels beginning with `.I1` survive object emission and disassembly. The test is minimal: `nop` under `.I1:` plus label-presence checks, integrating as a symbol/debug-printing regression. Risk is low; it mainly guards against label omission in objdump output.

## `sources/llvm-project/llvm/test/MC/Hexagon/multiple-pc4.s`
Negative/positive checker test for multiple predicate/control register writes in a packet. Important cases are `p0` plus `p3:0` or `c4` writes causing errors, while standalone `p3:0` and duplicate writes to the same predicate are accepted; it targets Hexagon packet constraint logic. Risk is readability because expectations use partial `rror:` matches; study as a precise legality matrix for predicate/control writes.

## `sources/llvm-project/llvm/test/MC/Hexagon/multiple_errs.s`
Ensures MC emits multiple independent packet errors from one bad packet. The packet both writes `r0` twice under the same predicate sense and includes solo-only `trap0(#15)`, so expected diagnostics cover register double-write and `isSolo`; it integrates as diagnostic completeness coverage. Risk is message wording brittleness.

## `sources/llvm-project/llvm/test/MC/Hexagon/new-value-check.s`
Diagnostic test for strict versus relaxed new-value producer/consumer validation. Key configuration is dual `RUN` lines with and without `-relax-nv-checks`, plus scenarios for opposite predicate sense, FPU-as-producer prohibition, predicated vs unconditional consumers, and valid identical-predicate cases; it depends on precise diagnostic notes and errors. Risk is high sensitivity to line numbers and diagnostic phrasing; study it as the semantic ruleset for `rX.new`.

## `sources/llvm-project/llvm/test/MC/Hexagon/newvalue_jump_ext_imm.s`
Regression for packets containing both extended immediates and new-value compare-jumps, especially around `.p2align`. Important forms are `r18 = ##65536` / `r19 = ##131072` followed by `cmp.*(...new...) jump`, plus a framed function case; it integrates as encoding/relaxation/layout interaction coverage. Risk is alignment-sensitive drift; study around emitted `immext` placement and preserved packet semantics.

## `sources/llvm-project/llvm/test/MC/Hexagon/non-relocatable.s`
Negative test asserting that a symbolic operand is rejected for an instruction form that cannot carry relocation. The single example `rol(r5:4,#r2)` is intentionally malformed; it integrates as relocation-eligibility validation. Risk is sparse context, so the file is mainly a guardrail.

## `sources/llvm-project/llvm/test/MC/Hexagon/not-over.s`
Checks that valid packets are not over-rejected as invalid, including fat packets that slim after compound formation. Important scenarios mix loads, new-value compare-jumps, `jumpr lr`, loop packets, and simple full packets; it depends on packet-classification logic rather than encoding bytes. Risk is that it documents expected permissiveness more than exact semantics; study as a non-regression suite for false-positive packet errors.

## `sources/llvm-project/llvm/test/MC/Hexagon/not_found.s`
Harness test for missing input file handling. It runs `llvm-mc` on `junk123.s` and checks the platform error string via `%errc_ENOENT`; integration role is CLI diagnostic coverage. Risk is environment-specific errno text, mitigated by Lit substitution.

## `sources/llvm-project/llvm/test/MC/Hexagon/nowarn.s`
Tests warning handling modes with Hexagon HVX assembly: normal warnings, `--no-warn`, and `--fatal-warnings`. Important configuration is the `.warning` directive plus packeted vector ops expected to warn; it integrates as frontend diagnostics policy coverage. Risk is non-obvious source of the second warning, so study both directive-driven and instruction-driven warnings.

## `sources/llvm-project/llvm/test/MC/Hexagon/offset.s`
Simple symbol arithmetic test showing `.set sym_d, sym_a + 8` produces the expected `.text` symbol-table value. It depends on `llvm-objdump -t` and integrates as assembler expression evaluation coverage. Risk is minimal; it is a crisp symbol-offset sanity test.

## `sources/llvm-project/llvm/test/MC/Hexagon/operand-range.s`
Negative range test for `mpyi` immediates that should require extension and are therefore invalid in the chosen form. It checks both `-256` and `256` via stderr `FileCheck`, integrating as operand-bound enforcement coverage. Risk is narrow scope but high signal for signed immediate range limits.

## `sources/llvm-project/llvm/test/MC/Hexagon/out_of_range.s`
Collects out-of-range immediate diagnostics for a 64-bit constant form and byte-compare immediates. Important failures are a `##` constant with low-part overflow and `cmpb.eq` using `-257` / `256`; it integrates as range-check coverage across different operand classes. Risk is message-format coupling, especially hex/decimal dual rendering.

## `sources/llvm-project/llvm/test/MC/Hexagon/packet-constraint-checks.s`
Focused negative suite for `HexagonMCChecker` packet legality diagnostics. Covered constraints are multiple writes to one register, writing read-only `PC`, and a new-value consumer without a producer; it depends on packet checker messaging rather than disassembly output. Risk is limited breadth, but the file is a compact map of fundamental packet invariants.

## `sources/llvm-project/llvm/test/MC/Hexagon/packetrelo.s`
Checks relocations emitted from a packet containing both `call ##foo` and `memw(##a) = r0`. Important artifacts are paired X-relocations like `R_HEX_B32_PCREL_X`/`R_HEX_B22_PCREL_X` and `R_HEX_32_6_X`/`R_HEX_16_X`, validated via `llvm-objdump -r -d`; it integrates at the ELF relocation writer boundary. Risk is high brittleness to relocation-print format; study as packetized extended-immediate relocation behavior.

## `sources/llvm-project/llvm/test/MC/Hexagon/parse-pound-hi.s`
Parser/encoder test for `#HI/#LO` and case variants in GP-relative operands and literal split-immediates. It exercises symbol-like tokens (`#HI`, `#lo_x`), functional forms `#HI(0x405000)` / `#LO(...)`, and a packet using `r19.h = #HI(-559030611)` with `.new`; integration role is macro-like immediate parsing coverage. Risk is syntax surface area and case/spacing sensitivity; study by separating name-like tokens from function-call forms.

## `sources/llvm-project/llvm/test/MC/Hexagon/pcrel.s`
Relocation test for `add(pc, ##foo@PCREL)`. Key outputs are `R_HEX_B32_PCREL_X` and `R_HEX_6_PCREL_X`, showing split fixups for an extended PC-relative materialization; it integrates with relocation selection logic. Risk is that one instruction form represents multiple backend layers, so it is worth tracing both relocations together.

## `sources/llvm-project/llvm/test/MC/Hexagon/plt-rel.s`
Covers PLT-related relocations for `@GDPLT` and `@LDPLT`, both direct and extended `##` call forms. Important outputs are `R_HEX_*_PLT_B22_PCREL` and paired extended variants `*_B32_PCREL_X` plus `*_B22_PCREL_X`; it integrates as ELF relocation mapping coverage. Risk is suffix-heavy relocation nomenclature; study by direct-vs-extended and GD-vs-LD pairs.

## `sources/llvm-project/llvm/test/MC/Hexagon/quad_regs.s`
Parser/disassembler test for Hexagon v66 HVX quad register syntax. The single instruction `v3:0.w = vrmpyz(v0.b,r0.b)` verifies quad-register parsing/printing under `-mhvx`; it integrates as ISA syntax enablement coverage. Risk is low but important because quad register syntax is easy to break in the parser.

## `sources/llvm-project/llvm/test/MC/Hexagon/reg_altnames.s`
Checks alternative scalar register names like `lr`, `sp`, and `fp.l`. Important forms are `xor(r21, lr)`, `sub(lr, r21)` storing to `sp`, and immediate assignment to `fp.l`; it depends on alias tables in the assembler and pretty-printer. Risk is alias ambiguity with architectural names; study as alias normalization coverage.

## `sources/llvm-project/llvm/test/MC/Hexagon/register-alt-names.s`
Printer-normalization test for alternative register names used in source. It shows `lr`, `fp`, and `sp` canonicalized to `r31`, `r30`, and `r29`, including pair syntax `lr:fp`; integration role is alias parsing/printing consistency. Risk is minimal but useful for user-facing assembly compatibility.

## `sources/llvm-project/llvm/test/MC/Hexagon/registers_readonly.s`
Negative test for writes to read-only `PC` via both `pc` and `c9` spellings. It uses `-mv5` and checks line-specific diagnostics, integrating as register semantic enforcement coverage. Risk is tied to alias handling: both names must stay equally protected.

## `sources/llvm-project/llvm/test/MC/Hexagon/relaxed_newvalue.s`
Checks that instruction relaxation does not break new-value producer tracking. The packet computes `r18 = add(r2, #-6)` and then uses `r18.new` in a compare-jump, with expected `immext` emission before the jump; it integrates at the interaction point of relaxation and new-value analysis. Risk is cross-pass coupling, which is why this regression is valuable.

## `sources/llvm-project/llvm/test/MC/Hexagon/reloc-data-sizes.s`
ELF relocation-size coverage for `.word`, `.short`, `.byte`, GOT, TPREL, and 8-byte data directives on Hexagon. Important note is that 8-byte data fixups collapse to `R_HEX_32` on this 32-bit target, validated via `.8byte` and `.quad`; it integrates with `HexagonELFObjectWriter` fixup lowering. Risk is subtle target-width assumptions; study the comment explaining why FK_Data_8 is not a distinct 64-bit relocation here.

## `sources/llvm-project/llvm/test/MC/Hexagon/reloc-directive.s`
Tests textual `.reloc` parsing/printing and emitted relocation records. Important coverage includes symbolic and absolute addends, `R_HEX_{NONE,8,16,32}`, and BFD relocation aliases; it depends on both assembler pretty-printing and object relocation tables. Risk is dual-surface brittleness because the file checks both asm echoing and ELF output.

## `sources/llvm-project/llvm/test/MC/Hexagon/reloc-tls-gd.s`
Covers TLS-related extended relocations in memory operands. Important symbols are `@GDGOT`, `@IEGOT`, `@TPREL`, and `@DTPREL`, each expected to map to a specific `R_HEX_*` relocation; it integrates as TLS relocation selection coverage. Risk is low but target ABI critical.

## `sources/llvm-project/llvm/test/MC/Hexagon/relocations.s`
Comprehensive Hexagon relocation matrix test spanning PC-relative branches, extended forms, GOT/TLS/GD/IE/LD variants, PLT, and split-immediate cases. Important structure is one labeled snippet per relocation kind, checked only via `llvm-objdump -r`; it integrates as the broadest relocation contract in this subset. Risk is maintenance burden and omission blindness; study by relocation family rather than file order.

## `sources/llvm-project/llvm/test/MC/Hexagon/ro-c9.s`
Minimal negative packet test proving writes to read-only `pc` are rejected. It overlaps conceptually with `registers_readonly.s` but focuses on packet syntax. Risk is low; it is a narrow regression pin.

## `sources/llvm-project/llvm/test/MC/Hexagon/ro-cc9.s`
Negative test for paired control-register write `c9:8 = r1:0`, which should fail because `c9` is read-only. Integration role is validating pair-register semantic checks, not just single-register aliases. Risk is again low but pair handling can bypass single-register checks if buggy.

## `sources/llvm-project/llvm/test/MC/Hexagon/smallcore_dis.s`
Disassembly-format test for `hexagonv67t` small-core packets. The file checks that memory operands disassemble with explicit `+#0` and packet braces/indentation remain stable; it integrates as arch-specific objdump output coverage. Risk is output-format sensitivity.

## `sources/llvm-project/llvm/test/MC/Hexagon/solo-axok.s`
Negative packet test for solo-only instruction constraints on older `hexagonv55`. The mixed packet includes `l2fetch` and other instructions and expects an “Instruction can only …” error, integrating as packet-slot/solo legality coverage. Risk is abbreviated expected text, but the intent is clear: catch isSoloAX misuse.

## `sources/llvm-project/llvm/test/MC/Hexagon/store-GPRel.s`
Encoding and pretty-print test for GP-relative stores, including `.new` store forms and implicit bare-immediate spellings. Key coverage spans `memb/memh/memw/memd`, explicit `gp+#...`, and packets where a producing add feeds a `.new` store; it integrates as GP-relative store parser/encoder coverage. Risk is normalization dependence between explicit and implicit address syntax.

## `sources/llvm-project/llvm/test/MC/Hexagon/sysregs.s`
Assembler printer test for many system register names and aliases, mostly pair moves like `r1:0 = s75:74` and the alias `pcycle`. It depends on register-name tables and integrates as textual alias coverage for special registers. Risk is long repetitive data that is easy to desync from the target register map; study by alias families rather than every line.

## `sources/llvm-project/llvm/test/MC/Hexagon/sysregs2.s`
Object/disassembly test for system-register read/write syntax, including many named aliases introduced by bug fixes. Important coverage includes both pair transfers (`sgp1:0`, `badva1:0`) and single names like `stid`, `elr`, `pmucnt*`, `s70`-`s80`; it integrates as parser+printer alias canonicalization coverage. Risk is large alias surface and historical bug-regression focus.

## `sources/llvm-project/llvm/test/MC/Hexagon/sysregs3.s`
Verifies exceptions to normal grouping rules for certain system registers such as `ssr` and `ccr:ssr`. The important role is packet grouping legality rather than opcode encoding, checked by ensuring mixed packets with memory ops still print correctly. Risk is that the underlying rule is implicit; study alongside the comment about grouping exceptions.

## `sources/llvm-project/llvm/test/MC/Hexagon/system-inst.s`
Broad encoding test for Hexagon system/cache/control instructions under `hexagonv65`. Important mnemonics include cache ops (`dcclean*`, `l2*`), software/system controls (`swi`, `wait`, `resume`, `start`, `brkpt`), TLB ops, special-register moves, and a final check that `swi` being `isSoloAX` still allows the packet shown; it integrates as privileged/system ISA MC coverage. Risk is heterogeneity: many subsystems share one file, so study by cache, TLB, control-flow/system, and special-register groups.

## `sources/llvm-project/llvm/test/MC/Hexagon/test.s`
Very small smoke test that `llvm-mc` accepts a mixed HVX/scalar packet on `hexagonv60`. Important content is simply `vmem` store plus scalar `memw` load in one packet; it integrates as a compile-only acceptance test. Risk is low, but it is useful as a minimal parser sanity check.

## `sources/llvm-project/llvm/test/MC/Hexagon/tied-ops.s`
Negative test for invalid tied operand usage involving `sub(##_start, asl(r1,#1))`. It checks that the assembler rejects the operand combination rather than mis-encoding it, integrating as operand-constraint validation. Risk is sparse context; it is mainly a targeted regression pin.

## `sources/llvm-project/llvm/test/MC/Hexagon/tprel_noextend.s`
Ensures `#undefined@TPREL` and `#undefined@DTPREL` immediate forms do not force `immext`. It integrates as a relocation/immediate lowering regression where TLS locals should fit the non-extended form. Risk is subtle because the absence of output (`CHECK-NOT: immext`) is the whole contract.

## `sources/llvm-project/llvm/test/MC/Hexagon/two-extenders.s`
Regression test for packets needing two extenders and for GP-relative vs absolute extended memory syntax. Important cases show both instructions in a packet receiving separate `immext`s, plus a large catalog contrasting non-extended `gp+#0x1000` with extended `##0x1000` loads/stores; it integrates at the relaxation/packetizer boundary. Risk is heavy output brittleness; study the first two packetized cases, then the GP-vs-absolute normalization table.

## `sources/llvm-project/llvm/test/MC/Hexagon/two_ext.s`
Checks relaxation can generate two extenders in a packet with two calls. The packet has predicated calls to `foo_a` and `foo_b`, and expected disassembly shows two `immext(#0)` lines; integration role is packet relaxation correctness. Risk is layout/relaxation sensitivity.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-alu.s`
HVX v60 ALU encoding corpus covering packed arithmetic, averages, absdiff, logical ops, shifts, shuffles, predicate-controlled vector ops, and conversion helpers. Important structure is dense `# CHECK` coverage of register-typed operands like `.b/.h/.w/.ub/.uh/.uw` and Q-predicate forms; it integrates as large-scale HVX instruction encoding coverage. Risk is sheer size and low local explanation; study by opcode families rather than linearly.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-misc.s`
Mixed HVX v65/v60 feature test spanning jumps, Q-register boolean ops, lookup/deal/shuff/align, scalar `rol`, cache global ops, vmux/vswap, histogram ops, and alias normalization. It depends on both scalar Hexagon and HVX parsers/disassemblers and integrates as a cross-feature regression bed. Risk is extreme heterogeneity; study it as a “miscellaneous gaps” file rather than a coherent subsystem.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-permute.s`
HVX v60 permutation coverage focused on `vpack`, `vpacke/o`, `vunpack`, `vdeal`, and `vshuff` unary forms. Important symbols are packed lane-width transformations (`.b`, `.h`, `.uh`, `.w`), making it useful for result-type intuition as well as encoding regression. Risk is packed-width confusion; study output lane types carefully.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-shift.s`
HVX shift/count test covering per-lane variable shifts and count-like ops `vcl0`, `vnormamt`, `vpopcount`. It integrates as vector-lane shift/count encoding coverage for `vlsr`, `vasl`, `vasr`, `vror`, and count transforms. Risk is that type suffixes drive semantics heavily; track `.h/.w/.uh/.uw` distinctions.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-vcmp.s`
HVX predicate compare-accumulate test for `vcmp.eq/gt` over multiple element widths and predicate combine operators `&=`, `|=`, `^=`. It depends on Q-register semantics and integrates as compare-to-predicate encoding coverage. Risk is repetitive structure obscuring width/signedness differences; study by operator and element type.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-vmem.s`
Large HVX vector memory test covering post-increment, base+offset, `m0/m1`, `:nt`, P/Q-predication, `.tmp/.cur`, and `.new` store consumers. Important symbols are `vmem`/`vmemu`, vector temporary/current destination forms, and many addressing modes; it integrates as the main HVX vector-memory syntax/encoding corpus. Risk is complexity of address-mode and destination-state combinations; study addressing mode families first, then `.tmp/.cur/.new` interactions.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-vmpy-acc.s`
HVX multiply-accumulate coverage with scalar-register and vector-register multiplier sources. Important instructions include `vdmpy`, `vrmpy`, `vtmpy`, `vmpy`, `vmpa`, `vmpyi`, `vmpyo`, and `vdsad`, mostly in `+=` forms; it integrates as accumulation-path encoding coverage. Risk is dense DSP semantics and mixed destination widths; study by accumulator width and source lane type.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-vmpy1.s`
Companion HVX multiply corpus for non-accumulate base forms across scalar-register and vector-register inputs. Important forms include `vdmpy`, `vrmpy`, `vtmpy`, `vmpyi`, `vmpa`, `vmpyie/o`, `vmpye/o`, and lane-width variants; integration role is broad base-form coverage for vector multiply syntax. Risk is overlap with `v60-vmpy-acc.s`; compare the two to see base vs accumulate families.

## `sources/llvm-project/llvm/test/MC/Hexagon/v60lookup.s`
Small focused HVX lookup/insert test for `vlut32`, `vlut16`, and `vinsert`. It integrates as a parser/encoder sanity check for immediate/register LUT selectors and `|=` accumulator spelling. Risk is low; study it as the compact lookup subset of the broader HVX misc files.

## `sources/llvm-project/llvm/test/MC/Hexagon/v62_all.s`
Auto-generated v62 HVX instruction sweep, each block mapping an internal opcode comment to one canonical assembly example and expected encoding. Important coverage spans new arithmetic, predicate/vector boolean ops, histogram ops, many predicated `vmem` destination-state combinations, and new LUT/round/saturate forms; it integrates as exhaustive arch-version coverage. Risk is low readability due to generated style; use the comment headers to navigate specific opcodes.

## `sources/llvm-project/llvm/test/MC/Hexagon/v62_jumps.s`
Regression that a compound packet is split into legal single instructions when needed on v62. The packet mixes `cmp.eq`, `p0.new` jump, and `r0=r1 ; jump`, and checks final emitted order/encoding; it integrates as packet-compounding legality coverage. Risk is subtle scheduling/packetization dependence.

## `sources/llvm-project/llvm/test/MC/Hexagon/v62a.s`
Short v62A instruction test for new scalar/vector forms like `vabsdiffb`, `vabsdiffub`, `vminub` returning a predicate, `vtrunehb`, `vtrunohb`, and `vsplatb`. It integrates as arch-extension enablement coverage beyond base v62. Risk is narrow breadth; treat it as feature-introduction spot checks.

## `sources/llvm-project/llvm/test/MC/Hexagon/v62a_regs.s`
Checks that v62-added control/system registers such as `framelimit`, `framekey`, `pktcount*`, and `utimer*` are accepted only on v62. It uses both positive v62 disassembly checks and negative v60 diagnostics, integrating as version-gated register-name coverage. Risk is version skew; study the positive/negative matrix.

## `sources/llvm-project/llvm/test/MC/Hexagon/v65_all.s`
Auto-generated v65 HVX feature sweep, focused here on gathers/scatters, prefix sums, newer absolute/saturating/multiply forms, and histogram variants. Important symbols include `vgather`, `vscatter`, `vmps`, `vprefixq*`, `vabs`, and `vrmpy` with pair-register scalar operands; it integrates as broad versioned ISA coverage. Risk is generated-file opacity; use comment headers as the opcode index.

## `sources/llvm-project/llvm/test/MC/Hexagon/v66.s`
Small v66 regression file for newer instructions like `vsatdw`, `vasrinto`, and `vadd(..., q0):carry:sat`. It also checks a packet where a vector result is immediately consumed by `vmem(...)=v4.new`, integrating as new-opcode plus `.new` interaction coverage. Risk is narrow scope but high value for freshly added ISA forms.

## `sources/llvm-project/llvm/test/MC/Hexagon/v67.s`
Single-opcode test for v67 `vrotr` on unsigned word lanes. It integrates as a focused enablement check for one new instruction form under `+hvx,+hvx-length128B`. Risk is low; it is a simple feature presence test.

## `sources/llvm-project/llvm/test/MC/Hexagon/v67_all.s`
Tiny v67 sweep for quad-register `vrmpyz` forms, including accumulate and `r0.ub++` post-increment scalar source syntax. It integrates as version-gated coverage for new quad/HVX forms. Risk is minimal but the post-increment scalar-lane syntax is worth noting.

## `sources/llvm-project/llvm/test/MC/Hexagon/v67t_align.s`
Arch-specific alignment/disassembly test showing how `.align 32` is padded into packets/nops on `hexagonv67t`. It depends on packet formatting in objdump and integrates as layout/output regression coverage. Risk is output-format brittleness.

## `sources/llvm-project/llvm/test/MC/Hexagon/v67t_arch.s`
Checks basic memory/new-value packet behavior on `hexagonv67t`, with and without `-mhvx`. It is effectively an architecture smoke test ensuring the core parser/disassembler path stays stable on that CPU. Risk is low.

## `sources/llvm-project/llvm/test/MC/Hexagon/v67t_option.s`
Duplicate-style alignment test driven by `-mv67t` option spelling instead of `-mcpu=hexagonv67t`. Integration role is confirming option aliases select the same arch behavior. Risk is tiny but useful for CLI compatibility.

## `sources/llvm-project/llvm/test/MC/Hexagon/v75_arch.s`
Smoke test for `hexagonv75` basic load and `.new` store packet formatting. It mirrors earlier arch smoke tests but locks in newer CPU-name behavior. Risk is low; it primarily guards target option plumbing.

## `sources/llvm-project/llvm/test/MC/Hexagon/v79_arch.s`
Same role as `v75_arch.s`, but for `hexagonv79`. It ensures basic memory syntax and packet printing remain unchanged on that arch level. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/Hexagon/v81_arch.s`
Same smoke/regression role for `hexagonv81`. It is useful because simple parser/disassembler breakage often first appears in per-CPU feature gating. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/Hexagon/vgather-new.s`
Bug regression for `vgather` classification causing bad `vtmp.new` encoding in a following store. Important evidence is the exact `-show-encoding` byte sequence for a packet with `if (q0) vtmp.h = vgather(...)` then `vmem(r1+#0) = vtmp.new`; it integrates at the instruction-classification/new-value boundary. Risk is implementation-specific but high-value because the comment states the historical root cause.

## `sources/llvm-project/llvm/test/MC/Hexagon/vpred_defs.s`
Checks that multiple vector predicate definitions plus a `vgather`/`VTMP.new` consumer packet do not trigger false multiple-definition errors. It integrates as packet checker coverage for Q-register defs and VTMP producer/consumer flow. Risk is diagnostic-only, but this is an important non-regression for HVX packet legality.

## `sources/llvm-project/llvm/test/MC/Hexagon/vscatter-slot.s`
Ensures packets containing a load and a `vscatter` or `:scatter_release` do not spuriously raise slot errors. Important cases combine `vmem` loads with `vscatter(...).h=` / `+=` and plain scatter-release memory ops; it integrates as packet-slot legality coverage for vector memory side effects. Risk is low, but gather/scatter packet rules are subtle.

## `sources/llvm-project/llvm/test/MC/Hexagon/vtmp_def.s`
Negative test asserting `VTMP` cannot be defined twice in one packet via two `vgather` ops. It integrates as special-register packet checker coverage. Risk is low and the failure mode is explicit.

## `sources/llvm-project/llvm/test/MC/Hexagon/z-instructions.s`
Tests v66 `z` register/vector load syntax, including coexistence with quad `vrmpyz` and `v13.tmp` in one packet. Important forms are `z = vmem(...)` with post-increment, base+offset, and `m0`, integrating as parser/disassembler support for the new `z` destination. Risk is that `z` is a special name with packet interactions; this file captures the basic accepted combinations.

## `sources/llvm-project/llvm/test/MC/Hexagon/zreg-post-inc.s`
Negative test for invalid new-value production when a predicated `z=vmem(r4++#0)` follows a predicated scalar `.new` store in the same packet. It integrates as a special-case packet/new-value legality check involving the `z` register and post-increment load. Risk is low, but it documents that `z` loads are not valid producers for that consumer.

## `sources/llvm-project/llvm/test/MC/Lanai/conditional_inst.s`
Lanai MC test for conditional branches, conditional ALU ops, SCC, and fixups. Important structure is `-show-encoding -show-inst`, exposing MCInst names like `BRCC`, `JR`, `SCC`, `ADD_R`, plus relocation kind `FIXUP_LANAI_25`; it integrates as both encoding and instruction-selection surface coverage. Risk is heavy dependence on exact MCInst dumps; study branch classes, SCC, then conditional ALU.

## `sources/llvm-project/llvm/test/MC/Lanai/ctrl-instructions.s`
Focused Lanai control-flow fixup test for `bt` to local and external labels. It depends on textual encoding plus `FIXUP_LANAI_25`, integrating as a relocation/fixup sanity check. Risk is minimal; this is a compact branch-fixup regression.

## `sources/llvm-project/llvm/test/MC/Lanai/lit.local.cfg`
Lit gate for Lanai tests, marking them unsupported unless `Lanai` is a configured target. It is the directory-level test enablement switch. Risk is negligible.

## `sources/llvm-project/llvm/test/MC/Lanai/memory.s`
Large Lanai memory-instruction matrix covering RM, RRM, SPLS, SLS, and SLI forms with pre/post increment, scaled, absolute, signed/unsigned byte/halfword loads, and relocation-bearing `hi(...)` operands. Important outputs include both encodings and `MCInst` operand dumps; integration role is comprehensive parser/encoder coverage for Lanai addressing modes. Risk is breadth and format brittleness; study by addressing-mode class headers already present in the file.

## `sources/llvm-project/llvm/test/MC/Lanai/v11.s`
Very broad Lanai assembler corpus covering ALU, branches, memory, shifts, stores, `sel.*` pseudos/conditionals, and misc ops like `leadz`, `trailz`, `mov`, `nop`. It relies on `-show-encoding` only, integrating as a legacy comprehensive opcode map. Risk is size and sparse comments; study it as a catalog organized by mnemonic families.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-arith.s`
LoongArch floating-point arithmetic encoding test for the `D` extension, with dual 32/64-bit target runs. Important symbols are double-precision arithmetic/multiply-add/min/max/classify/reciprocal ops like `fadd.d`, `fmadd.d`, `fmaxa.d`, `frsqrt.d`; note the comment that `D` implies `F`. Risk is low; this is straightforward opcode coverage, best studied as unary vs binary vs ternary FP ops.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-bound-check.s`
Tests double-precision boundary-check memory ops such as `fldgt.d`, `fldle.d`, `fstgt.d`, and `fstle.d`. It integrates as feature-specific encoding coverage for the memory-check instruction subset. Risk is small because only a few forms are covered.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-branch.s`
Single-instruction test for FP condition-code branch `bceqz` in the D-enabled suite. It depends on both assembly printing and object disassembly matching. Risk is minimal; it is mostly a sentinel for FP branch availability.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-comp.s`
Comprehensive double-precision FP compare-condition encoding matrix. Important symbols are `fcmp.*.d` across ordered/unordered, signaling/quiet variants, all writing `$fcc0`; it integrates as condition-code opcode coverage. Risk is repetitive but valuable because condition mnemonic tables are easy to miswire.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-conv.s`
Covers double-precision FP conversion, rounding, and integer-format crossing ops. Important forms include `fcvt.s.d`, `fcvt.d.s`, `ffint.*`, `ftint.*`, `ftintr*`, and `frint.d`; it integrates as conversion opcode coverage for both LA32/LA64 where allowed. Risk is semantic density in suffixes (`rm/rp/rz/rne`); study rounding-mode families carefully.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-invalid.s`
Negative test that `movgr2fr.d` and `movfr2gr.d` require LA64 and fail on `loongarch32`. It integrates as feature-gating diagnostic coverage for D-related move instructions. Risk is low.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-memory.s`
Double-precision FP load/store and indexed memory encoding test. Important instructions are `fld.s`, `fld.d`, `fst.d`, `fldx.d`, and `fstx.d`; it integrates as memory-op coverage for FP register classes. Risk is low, but note the mix of scalar-single and double ops under the D umbrella.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-move.s`
Tests FP move/select and LA64-only double register transfer instructions. Important symbols are `fmov.{s,d}`, `fsel`, `movgr2frh.w`, and under `.ifdef LA64`, `movgr2fr.d` / `movfr2gr.d`; it integrates both encoding and feature gating. Risk is conditional complexity across targets; study the `.ifdef LA64` split.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-arith.s`
Base single-precision FP arithmetic encoding suite for LoongArch. Important coverage mirrors the D file but for `.s` ops: arithmetic, fused multiply-add, min/max, abs/neg/sqrt, reciprocal approximations, scale, copy-sign, and classify; it integrates as baseline FP opcode coverage. Risk is low and the structure is regular.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-bound-check.s`
Single-precision counterparts to boundary-check memory ops (`fldgt.s`, `fldle.s`, `fstgt.s`, `fstle.s`). It integrates as opcode coverage for the checked-load/store subset in the F extension. Risk is small.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-branch.s`
Two-case FP condition-code branch test for `bceqz` and `bcnez`. It integrates as basic branch encoding coverage for `$fcc` consumers. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-comp.s`
Full single-precision FP compare matrix mirroring the D version. Important symbols are `fcmp.{caf,cun,ceq,...,sune}.s`, all targeting `$fcc0`; it integrates as mnemonic-table validation for F-extension compares. Risk is primarily repetition, but this is exactly the kind of table-driven area where coverage matters.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-conv.s`
Single-precision conversion/rounding test covering `ffint.s.w`, `ftint.w.s`, `ftintr*`, and `frint.s`. It integrates as baseline conversion opcode coverage for the F extension. Risk is low; the main study point is the meaning of each rounding suffix.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-memory.s`
Single-precision load/store and indexed memory encoding test. Key ops are `fld.s`, `fst.s`, `fldx.s`, and `fstx.s`, integrating as the basic FP memory-access coverage set. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-move.s`
Covers FP moves between FP regs, GPRs, FCSRs, and condition-code registers. Important symbols are `movgr2fr.w`, `movfr2gr.s`, `movgr2fcsr`, `movfcsr2gr`, `movfr2cf`, `movcf2fr`, `movgr2cf`, and `movcf2gr`; it integrates as register-class crossing coverage. Risk is the large alias/register-class surface; study by transfer direction.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/arith.s`
Core LoongArch integer arithmetic/logic encoding suite, with shared LA32/LA64 coverage plus an `.ifdef LA64` block for 64-bit-only ops. Important symbols span `add/sub/addi`, `alsl*`, `lu12i/lu32i/lu52i`, set-less-than, PC-relative materializers, bitwise ops, multiply/divide/mod families; it integrates as foundational opcode coverage. Risk is breadth and target-conditional complexity; study common ops first, then the LA64 block.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/atomic.s`
Comprehensive atomic instruction encoding test. Shared coverage is `ll.w`/`sc.w`; LA64-only coverage adds `amswap/amadd/amand/amor/amxor/ammax/ammin`, db variants, `amcas*`, `ll.d/sc.d`, `sc.q`, and `llacq/screl`; it integrates as a wide memory-ordering and atomic opcode suite. Risk is constraint-heavy semantics hidden from this file; study ordinary, `_db`, compare-and-swap, then LL/SC families.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/barrier.s`
Tiny encoding test for `dbar` and `ibar`. It integrates as barrier-instruction smoke coverage for both LA32 and LA64. Risk is negligible.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bit-manipu.s`
Covers bit-manipulation, count, byte-pick, reverse, and bitfield insert/pick instructions. Shared forms include `ext.w.*`, `clo/clz/cto/ctz`, `bytepick.w`, `revb`, `bitrev`, `bstrins/pick.w`, `maskeqz/masknez`; LA64 adds 64-bit forms like `clo.d`, `revb.d`, `bstrpick.d`. Risk is hidden operand constraints around bitfield bounds; study shared vs LA64-only sections.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bit-shift.s`
Encoding suite for register and immediate shifts/rotates on word and, conditionally, doubleword sizes. Important symbols are `sll/srl/sra/rotr`, plus immediate forms `slli/srli/srai/rotri`; it integrates as core bit-shift opcode coverage. Risk is straightforward, with the main distinction being immediate width differences between LA32 and LA64.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bound-check.s`
LoongArch64-only encoding test for boundary-check loads/stores over byte/half/word/dword sizes. Important forms are `ldgt.*`, `ldle.*`, `stgt.*`, and `stle.*`; it integrates as coverage for this special memory-protection sub-ISA. Risk is low.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/branch.s`
Basic branch/jump encoding matrix for LoongArch integer branches. Important symbols are `beq/bne/blt/bge/bltu/bgeu`, zero-compare branches, unconditional `b/bl`, and `jirl`; it integrates as core control-flow opcode coverage. Risk is low and the file is easy to use as a quick branch mnemonic map.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/crc.s`
LoongArch64 CRC instruction test. It covers `crc.*` and `crcc.*` across byte/half/word/dword input widths while producing word results, integrating as niche ISA extension coverage. Risk is low.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid-dis.s`
Disassembler negative test confirming data shorter than one instruction word renders as `<unknown>`. It uses `.2byte 0x2211` and checks two unknown bytes, integrating as objdump robustness coverage for truncated instruction streams. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid.s`
Large negative test for shared LoongArch integer diagnostics: out-of-range immediates, invalid mnemonics/registers, wrong operand counts/types, feature gating, and bitfield `msb < lsb`. It depends heavily on exact parser diagnostics and integrates as the primary assembler validation suite for the base integer ISA. Risk is line-number/message brittleness; study by the comment-grouped immediate classes and constraint categories.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid64.s`
LA64-specific negative suite for 64-bit immediates, bitfield widths, 64-bit loads/stores, and atomic operand constraints. Important checks include `alsl.wu/d`, `bytepick.d`, 6-bit shift immediates, `lu52i.d`, `ldptr/stptr`, `pcaddu18i`, and the rule that atomic `$rd` must differ from `$rk/$rj`; it integrates as LA64-only assembler constraint coverage. Risk is again diagnostic brittleness, but the grouped comments make it a good rule catalog.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/memory.s`
Main integer memory-access encoding suite for LoongArch. Shared coverage spans `ld/st` byte/half/word, unsigned loads, and `preld`; LA64 adds `ld.wu`, `ld.d/st.d`, indexed `ldx/stx`, and pointer forms `ldptr/stptr`; it integrates as central addressing-mode coverage. Risk is target-conditional surface area; study shared base-offset ops before LA64 indexed/pointer extensions.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/misc.s`
Miscellaneous LoongArch instruction test covering traps, time reads, `cpucfg`, `ud`, and LA64-only `asrtle.d`, `asrtgt.d`, `rdtime.d`. Important subtlety: on LA64 the encoding printed as `ud 0` disassembles as `amswap.w $zero, $ra, $zero`, so the file checks both assembler spelling and object decoding behavior. Risk is that aliasing/disassembly canonicalization can be surprising; this is the main study note.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/pseudos.s`
Very small pseudo-instruction test for `nop` and `move`. It integrates as alias lowering/printing coverage rather than unique opcode coverage. Risk is low.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Privilege/invalid.s`
Negative privilege-ISA test checking `csrxchg` register restrictions, LA64-only `iocsrrd.d/iocsrwr.d` gating, and `lddir` uimm8 range enforcement. It integrates as parser/feature validation for privileged instructions. Risk is low.

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Privilege/valid.s`
Broad privilege-instruction encoding suite. Shared coverage includes CSR ops, IOCSR reads/writes, cache/TLB ops, `lddir`, `ldpte`, `ertn`, `dbcl`, and `idle`; LA64 adds `iocsrrd.d` and `iocsrwr.d`; it integrates as the positive companion to the privilege invalid tests. Risk is moderate due to many subsystems in one file.

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/cfi.s`
Directive test for `.cfi_offset` register-name parsing on LoongArch, including GPR aliases (`fp`) and FP regs (`f10`, `fs0`). The `.ifdef ERR` block intentionally triggers invalid-register diagnostics for bad names and vector regs, integrating as assembler directive parsing coverage rather than instruction coverage. Risk is directive-specific register mapping drift; study the accepted register-number translations.

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/data.s`
Directive/data-layout test for `.byte/.half/.word/.dword` and aliases like `.2byte`, `.short`, `.long`, `.8byte`. It checks both printed assembly normalization and emitted little-endian bytes, while the error block validates literal-range diagnostics; integration role is data directive semantics. Risk is endianness awareness and range wording, both explicit in the checks.

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-invalid.s`
Negative parser test for malformed `.option` directives and stack misuse of `.option pop`. It covers missing identifiers, unknown options (warning), and extra trailing tokens, integrating as directive syntax/stack-state validation. Risk is that warnings and errors coexist; the file documents both.

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-pushpop.s`
Tests `.option push/pop` state stacking for relax/norelax and verifies corresponding relocation emission. Important integration points are `la.pcrel` expansion to `pcalau12i` + `addi.d` and conditional presence of `R_LARCH_RELAX`; study note is that `pop` must restore the full prior feature state, not just the last toggled bit. Risk is relocation-order brittleness.

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-relax.s`
Simpler relax/norelax directive test without stack nesting. It verifies that `.option relax` adds `R_LARCH_RELAX` alongside `PCALA_*` relocations for `la.pcrel`, while `.option norelax` suppresses them; integration role is direct relocation-policy coverage. Risk is low.

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/aliases-br.s`
Macro/alias test showing branch aliases canonicalize to base instructions, e.g. `bgt` -> `blt` with operands swapped. It also covers zero-comparison aliases like `bltz/bgtz/blez/bgez`; integration role is assembler alias lowering. Risk is low, but operand swapping is the key study point.

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/aliases-la-bad.s`
Negative tests for `la`/`la.global` macros requiring a bare symbol name. It rejects extra operands and numeric immediates, integrating as macro operand validation coverage. Risk is minimal.


