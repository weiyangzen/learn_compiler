## `sources/binutils-gdb/gas/testsuite/gas/v850/arith.s`
Purpose: positive GAS opcode coverage for V850 arithmetic/shift/saturating instructions. Important symbols: global entry `arith_opcodes`; exercises register, immediate, and 3-operand forms like `addi`, `mulhi`, `satsubi`, `sar/shl/shr` with edge immediates such as `31`. Dependencies/integration: consumed by the V850 GAS testsuite to validate parser and encoder coverage. Risks/study: no expected diagnostics or disassembly checks are embedded here, so it mainly guards acceptance/encoding breadth, not semantic correctness.

## `sources/binutils-gdb/gas/testsuite/gas/v850/bit.s`
Purpose: positive coverage for V850 bit-memory instructions. Important symbols: global `bit`; tests `clr1/not1/set1/tst1` with bit index `5` and displacement form `16[r6]`. Dependencies/integration: relies on V850 operand parsing for bit index plus memory operand syntax. Risks/study: narrow operand coverage; useful as a minimal syntax/encoding reference for bit ops.

## `sources/binutils-gdb/gas/testsuite/gas/v850/branch.s`
Purpose: positive branch-condition coverage for V850 conditional/unconditional branches. Important symbols: global `bcc`; self-referential label target exercises many aliases (`bgt/bge/.../bz/bnz/br/bsa`). Dependencies/integration: tests branch mnemonic table and relative branch encoding acceptance. Risks/study: all branches go to the same local label, so this is mostly mnemonic recognition coverage, not range-edge testing.

## `sources/binutils-gdb/gas/testsuite/gas/v850/compare.s`
Purpose: positive coverage for compare/test and condition-code materialization. Important symbols: global `compare`; includes `cmp` register/immediate forms, `tst`, and a broad `setf` condition list (`v/nv/c/.../gt`). Dependencies/integration: validates condition-name parsing and encoding for V850 compare-family instructions. Risks/study: strong mnemonic coverage, but no explicit relocation/range/error cases.

## `sources/binutils-gdb/gas/testsuite/gas/v850/fepsw.s`
Purpose: minimal test for system-register name parsing. Important symbols: a single `ldsr r17,fepsw`. Dependencies/integration: hits assembler support for named V850 special register `fepsw`. Risks/study: tiny smoke test; useful when tracing control-register name tables.

## `sources/binutils-gdb/gas/testsuite/gas/v850/hilo.s`
Purpose: relocation/modifier syntax coverage for `lo`, `hi`, and `hi0`. Important symbols: immediate constant `0xdeadbeef` used through `movea`/`movhi`. Dependencies/integration: validates expression modifier handling before encoding. Risks/study: constant-only case; does not show symbol-based relocation records.

## `sources/binutils-gdb/gas/testsuite/gas/v850/hilo2.s`
Purpose: edge test for `hi(symbol)` handling across a nonzero origin. Important symbols: `.org 0x10000`, `movea hi(blah),r0,r1`, label `blah`. Dependencies/integration: depends on location-counter handling plus modifier evaluation. Risks/study: specifically interesting for high-half extraction when symbol address crosses 16-bit boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/v850/jumps.s`
Purpose: positive coverage for V850 jump/call forms. Important symbols: global `jumps`; tests `jarl`, indirect `jmp [r5]`, and `jr`. Dependencies/integration: validates direct and indirect control-transfer syntax/encoding. Risks/study: minimal but useful for distinguishing branch vs jump operand forms.

## `sources/binutils-gdb/gas/testsuite/gas/v850/logical.s`
Purpose: positive coverage for logical operations. Important symbols: global `logicals`; exercises `and/andi/not/or/ori/xor/xori`. Dependencies/integration: parser/encoder coverage for register and immediate logical forms. Risks/study: straightforward smoke test with no edge conditions.

## `sources/binutils-gdb/gas/testsuite/gas/v850/mem.s`
Purpose: positive coverage for load/store addressing forms on V850. Important symbols: global `memory`; includes `ld.{b,h,w}`, `st.{b,h,w}`, and EP-relative short forms `sld.*`/`sst.*`. Dependencies/integration: validates displacement parsing, register names like `ep`, and width-specific opcodes. Risks/study: useful operand-syntax map for normal vs short data area accesses.

## `sources/binutils-gdb/gas/testsuite/gas/v850/misc.s`
Purpose: positive coverage for miscellaneous privileged/control instructions. Important symbols: global `misc`; includes `di/ei/halt/nop/reti/trap`, `ldsr r7,psw`, `stsr psw,r7`. Dependencies/integration: hits control register name resolution and trap immediate bounds. Risks/study: only two trap immediates shown (`0`, `31`); enough to show accepted range endpoints.

## `sources/binutils-gdb/gas/testsuite/gas/v850/move.s`
Purpose: positive coverage for move/immediate-address instructions. Important symbols: global `move`; exercises `mov` register/immediate and `movea/movhi`. Dependencies/integration: basic operand-form parsing for data movement. Risks/study: good starter file for V850 immediate syntax differences.

## `sources/binutils-gdb/gas/testsuite/gas/v850/pr19937.s`
Purpose: regression test for PR19937 around `ld.bu` FMT14 encoding/acceptance. Important symbols: `_start`, `exit`, `data`; compares `ld.bu` and `ld.b` at offsets `0x0/0x4/0x8` from `r10`. Dependencies/integration: targets a historical assembler bug in load-byte-unsigned handling. Risks/study: narrow regression; comment indicates the exact instruction format under test.

## `sources/binutils-gdb/gas/testsuite/gas/v850/range.s`
Purpose: immediate/address range test for V850 load syntax. Important symbols: single `ld.b 0xff62[r0],r0`. Dependencies/integration: stresses how the assembler interprets a large displacement literal. Risks/study: without expected diagnostics in file, value is mainly as a regression input for signed/unsigned displacement handling.

## `sources/binutils-gdb/gas/testsuite/gas/v850/reloc.s`
Purpose: relocation/modifier coverage for V850 small-data related expressions. Important symbols: `lo/foo`, `hi/foo`, `hi0/foo`, `zdaoff(_foo)`, `tdaoff(_foo)`, `sdaoff(_foo)`. Dependencies/integration: validates backend-specific relocation generation for zero/tiny/small data area addressing. Risks/study: strong reference file for V850 relocation modifier vocabulary.

## `sources/binutils-gdb/gas/testsuite/gas/v850/split-lo16.s`
Purpose: regression coverage for low-16 splitting across arithmetic and memory forms. Important symbols: `hi(foo)`, `lo(foo)`, numeric `lo(...)` expressions, and PR 28292 case `st.b r10, VSWC[r0]`. Dependencies/integration: stresses relocation splitting and constant truncation in loads/stores/adds. Risks/study: mixes symbolic and literal low-half cases; especially relevant for fixup generation correctness.

## `sources/binutils-gdb/gas/testsuite/gas/v850/v850e1.s`
Purpose: broad positive opcode coverage for V850E1 extensions. Important symbols/configuration: `.align 0`; many extended mnemonics including `bsh/bsw/callt/cmov/dispose/divu/prepare/sasf/sxb/zxh`, FP-like register save examples, and `prepare {r20,r24,r25,r26},0,-10`. Dependencies/integration: exercises operand parsing for register lists, memory shorthand, immediate widths, and architecture-specific instructions. Risks/study: high coverage but still purely acceptance/encoding oriented; a good survey of V850E1 syntax surface.

## `sources/binutils-gdb/gas/testsuite/gas/vax/broken_word.s`
Purpose: tests VAX `.word` case-table fixups where branch/jump synthesis is needed for out-of-range case offsets. Important symbols: function `asmfn`, table labels `.casetable`/`.casetableend`, cases `case1/2/3`, and large `.skip` gaps to force one case out of signed-word reach. Dependencies/integration: tied directly to GAS “broken word” relaxation logic for switch tables and VAX disassembly expectations. Risks/study: this is a key consumer of the generic `rs_broken_word` machinery visible later in `write.c`.

## `sources/binutils-gdb/gas/testsuite/gas/vax/elf-rel.s`
Purpose: VAX ELF relocation coverage across data and text reloc kinds. Important symbols: `data_vax_{8,16,32}`, `text_vax_pc{8,16,32}`, `text_vax_plt32`, `text_vax_got32`; uses `b\``/`w\``/`l\`` relocation prefixes and addends. Dependencies/integration: validates backend relocation parsing/creation for absolute, PC-relative, PLT, and GOT references. Risks/study: dense relocation vocabulary sample; especially useful for ABI/tooling work.

## `sources/binutils-gdb/gas/testsuite/gas/vax/flonum.s`
Purpose: data-directive coverage for VAX floating encodings. Important symbols: directives `.float/.ffloat/.f_floating/.double/.dfloat/.d_floating/.gfloat/.g_floating/.hfloat/.h_floating`. Dependencies/integration: tests assembler numeric parser plus target-specific float format emission. Risks/study: no labels or runtime use; purely binary encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/vax/quad.s`
Purpose: immediate quadword encoding test, likely for a.out-style register naming. Important symbols: `movq $0xaabbccdd12345678,r0`, `.p2align 2`. Dependencies/integration: checks 64-bit immediate parsing and encoding in VAX syntax without `%` registers. Risks/study: tiny but useful to compare with ELF syntax variant.

## `sources/binutils-gdb/gas/testsuite/gas/vax/quad_elf.s`
Purpose: ELF-syntax counterpart to `quad.s`. Important symbols: `movq $0xaabbccdd12345678,%r0`. Dependencies/integration: distinguishes backend/parser behavior for `%` register style. Risks/study: compare directly against `quad.s` when tracing syntax-mode differences.

## `sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_def.s`
Purpose: broad positive opcode matrix for baseline Visium ISA. Important symbols: `begin`, `nsrel`, `sreg`; covers memory ops, arithmetic, branch conditions, flag ops, immediates, and delay-slot style sequencing. Dependencies/integration: exercises opcode table, condition aliases, register classes, EAM access syntax, and range limits on immediate fields. Risks/study: foundational coverage file; later `gr5`/`gr6` variants extend it with newer features.

## `sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_gr5.s`
Purpose: Visium GR5 opcode coverage, extending baseline with floating-point instructions. Important symbols: same core blocks as `allinsn_def.s` plus `fpinst`, `fpuread`, `fabs/fadd/.../fcmpe`. Dependencies/integration: validates `-mtune=gr5`-level instruction acceptance and FP register syntax. Risks/study: useful for separating baseline integer ISA support from GR5 FP additions.

## `sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_gr6.s`
Purpose: Visium GR6 opcode coverage, extending GR5 with newer compare and bit-manipulation forms. Important symbols: adds `fcmp/fcmpe` short forms, `bmd/bmi`, `wrtl/wrtu`, and slightly different branch sequencing. Dependencies/integration: targets GR6-specific parser/encoder behavior. Risks/study: compare with `gr5` to identify ISA deltas and special operand restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/visium/basereg.s`
Purpose: negative test for “base register not ready” hazards. Important symbols/configuration: DejaGnu directives `{ dg-do assemble }`, `{ dg-options "-mtune=mcm" }`; each marked instruction expects a `dg-error`. Dependencies/integration: validates assembler scheduling/operand-readiness diagnostics under MCM tuning. Risks/study: comments encode the expected failure contract; important for hazard-check logic, not encoding.

## `sources/binutils-gdb/gas/testsuite/gas/visium/bra-1.s`
Purpose: minimal branch encoding smoke test for `bra`. Important symbols: label `foo`, `bra tr,r21,r21` with following `nop`. Dependencies/integration: likely paired with expected disassembly/output file elsewhere. Risks/study: too small to explain semantics, but good for direct branch-form syntax.

## `sources/binutils-gdb/gas/testsuite/gas/visium/brr-1.s`
Purpose: branch-relative form test with repeated local/absolute targets and delay-slot bodies. Important symbols: `foo`; `brr tr,foo`, `brr tr,0`, trailing `brr fa,.`. Dependencies/integration: useful for verifying relocation/disassembly of short branches. Risks/study: `brr-1.s` and `brr-2.s` are identical inputs, so differences likely live in external expected files/options.

## `sources/binutils-gdb/gas/testsuite/gas/visium/brr-2.s`
Purpose: duplicate of `brr-1.s`, likely used under a different test harness expectation. Important symbols: same `foo` branch pattern. Dependencies/integration: test differentiation is external, not visible here. Risks/study: avoid inferring behavior from filename alone; source itself is identical.

## `sources/binutils-gdb/gas/testsuite/gas/visium/brr_backward.s`
Purpose: negative range test for backward `brr` targets. Important symbols/configuration: large `.rept` blocks at `L1`/`L2`; second `brr tr,L2` carries `{ dg-error "out of range" }`. Dependencies/integration: checks exact branch reach computation. Risks/study: precise off-by-one coverage because first case is accepted and second rejected.

## `sources/binutils-gdb/gas/testsuite/gas/visium/brr_forward.s`
Purpose: negative range test for forward `brr` targets. Important symbols/configuration: first `brr tr,L1` should fit; second `brr tr,L2` should trigger `{ dg-error "out of range" }`. Dependencies/integration: complements backward-range testing. Risks/study: useful when auditing branch displacement limit calculations.

## `sources/binutils-gdb/gas/testsuite/gas/visium/fcmp.s`
Purpose: negative syntax/semantic test for new GR6 `FCMP/FCMPE` destination restrictions. Important symbols/configuration: `{ dg-options "-mtune=gr6" }`; first `fcmp r1, f1, f2` expects error “can only use r0 as Dest register”, followed by accepted `fcmp r0,...` and short `fcmp f1,f2`. Dependencies/integration: enforces operand validation, not just opcode recognition. Risks/study: concise regression around an architectural constraint.

## `sources/binutils-gdb/gas/testsuite/gas/visium/high-1.s`
Purpose: `%u/%l` high/low expression modifier coverage. Important symbols: `foo`, current-location expressions `.+8`/`.+4`, and literal `0x12348765`. Dependencies/integration: tests modifier parsing for symbols, constants, and dot-relative expressions. Risks/study: useful reference for how Visium spells high/low reloc expressions.

## `sources/binutils-gdb/gas/testsuite/gas/visium/immed-1.s`
Purpose: complex immediate-expression parsing test. Important symbols: label `bar`; uses dot arithmetic, masking, and spacing to produce various immediate values. Dependencies/integration: validates expression evaluator behavior in immediates. Risks/study: good file for studying relocation-vs-constant folding decisions.

## `sources/binutils-gdb/gas/testsuite/gas/visium/rela-1.s`
Purpose: relocation-bearing cross-section branch/immediate test. Important symbols: sections `.text`/`.text2`, label `label`, `%u/%l label`, `brr`, `bra`. Dependencies/integration: stresses reloc generation for branch and split-address forms across sections. Risks/study: helpful for RELA handling because target label is in a different section.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/allinsn.s`
Purpose: broad WebAssembly text-assembly opcode coverage. Important symbols/configuration: no labels except `signature FvildffdliE`; covers control flow, memory ops with `a=0` alignment syntax, numeric conversions, reinterpretations, constants, and block signatures like `block[]`, `if[i]`, `loop[l]`. Dependencies/integration: validates GAS wasm32 parser for the textual instruction dialect and immediate arity rules. Risks/study: no module scaffolding or expected diagnostics; excellent opcode surface survey.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/disass-2.s`
Purpose: minimal disassembly smoke test input. Important symbols: `.text`, `get_local 0`, `get_global 0`. Dependencies/integration: likely paired with external disassembly expectation. Risks/study: source alone is too small to show differences from `disass.s`.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/disass.s`
Purpose: identical minimal disassembly smoke test input. Important symbols: `.text`, `get_local 0`, `get_global 0`. Dependencies/integration: differentiation is external to this source. Risks/study: do not infer semantic differences from filename.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-10.s`
Purpose: negative parser/range test for illegal `br_if -2`. Important symbols: single invalid instruction. Dependencies/integration: checks rejection of negative branch depth. Risks/study: one of many single-case wasm parser tests.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-11.s`
Purpose: negative test for malformed `br_table 0 0 0`. Dependencies/integration: validates operand-count/shape rules for `br_table`. Risks/study: meaningful only with external expected error.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-12.s`
Purpose: negative test for malformed `br_table 0 1 2`. Dependencies/integration: another distinct arity/structure failure case. Risks/study: useful to distinguish accepted table syntax from arbitrary integer lists.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-13.s`
Purpose: negative test for malformed `br_table 2 0`. Dependencies/integration: checks parser handling of insufficient/default target structure. Risks/study: complements other `br_table` invalid forms.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-14.s`
Purpose: negative test for missing operands to `br_table`. Dependencies/integration: parser completeness check. Risks/study: simplest arity failure.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-15.s`
Purpose: negative test for invalid type annotation on `br_table[i]`. Dependencies/integration: rejects signature suffixes where unsupported. Risks/study: clarifies that not every control op accepts block-type suffix syntax.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-16.s`
Purpose: negative arity test for `call 0 1`. Dependencies/integration: checks that direct call accepts one immediate only. Risks/study: tiny parser guard.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-17.s`
Purpose: negative test for invalid typed form `call[i] 0`. Dependencies/integration: rejects unsupported suffix syntax on `call`. Risks/study: syntax-boundary coverage.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-18.s`
Purpose: negative test for spurious operand on `drop`. Dependencies/integration: zero-arity enforcement. Risks/study: trivial but useful for tokenizer/parser robustness.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-19.s`
Purpose: negative test for invalid `else[i]`. Dependencies/integration: rejects suffixed `else`. Risks/study: one-instruction grammar edge case.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-2.s`
Purpose: negative test for invalid block signature `block[ii]`. Dependencies/integration: validates block-type grammar. Risks/study: distinguishes allowed single-type forms from invalid composites.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-20.s`
Purpose: negative test for invalid `end[i]`. Dependencies/integration: rejects typed `end`. Risks/study: grammar edge case.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-21.s`
Purpose: negative test for spurious operand on `f32.abs`. Dependencies/integration: zero-arity numeric op enforcement. Risks/study: straightforward parser check.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-24.s`
Purpose: negative mnemonic spelling test for `f32.demote_f32`. Dependencies/integration: ensures correct slash-form mnemonic is required. Risks/study: catches alternative spelling drift.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-25.s`
Purpose: negative operand-order test for `f32.load 0 a=0`. Dependencies/integration: checks memory-operand syntax ordering. Risks/study: useful when tracing wasm-specific immediate parser.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-3.s`
Purpose: negative block signature test for `block[li]`. Dependencies/integration: parser validation for signature tokens. Risks/study: another malformed-type variant.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-4.s`
Purpose: negative block signature test for `block[q]`. Dependencies/integration: rejects unsupported type code. Risks/study: compact invalid-token coverage.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-5.s`
Purpose: negative test for illegal operand on `block 3`. Dependencies/integration: arity/type enforcement on block start. Risks/study: helps pin down accepted block syntax.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-6.s`
Purpose: negative test for `block[i] 3` with extra operand. Dependencies/integration: combination of valid-looking signature plus invalid immediate. Risks/study: useful parser disambiguation case.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-7.s`
Purpose: negative test for missing operand on `br`. Dependencies/integration: branch-depth arity check. Risks/study: minimal parser guard.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-8.s`
Purpose: negative test for extra operand on `br 0 1`. Dependencies/integration: branch-depth arity enforcement. Risks/study: complements missing/negative depth cases.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal-9.s`
Purpose: negative test for `br -1`. Dependencies/integration: rejects negative branch depth. Risks/study: paired with `br_if -2` style cases.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/illegal.s`
Purpose: generic negative input duplicate of `illegal-2.s`. Dependencies/integration: likely historical/default testcase name. Risks/study: source-level duplication; external harness likely differs.

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/reloc.s`
Purpose: relocation syntax coverage for wasm32 special reloc modifiers. Important symbols: `f@plt{__sigchar_FiiiiiiiE}`, `x@got`, `f@gotcode`. Dependencies/integration: validates relocation-expression parsing for PLT/GOT-like wasm targets. Risks/study: pure relocation input; useful for ABI-facing work.

## `sources/binutils-gdb/gas/testsuite/gas/xgate/abi.s`
Purpose: minimal XGATE ABI smoke test. Important symbols: `.sect .text`, global `L1`, `rts`. Dependencies/integration: confirms section/global/function-end basics for target assembler. Risks/study: tiny placeholder-style input.

## `sources/binutils-gdb/gas/testsuite/gas/xgate/all_insns.s`
Purpose: broad positive opcode coverage for XGATE ISA. Important symbols: `_start`, many sequential labels `L0...L106`, `END_CODE`; covers arithmetic, branches, bitfield ops, loads/stores, shifts, control transfers, semaphore ops, and register transfers. Dependencies/integration: exercises the XGATE opcode parser and encoder across immediate, symbol, and addressing variants. Risks/study: strong breadth but little explicit negative/range testing; useful master syntax catalog.

## `sources/binutils-gdb/gas/testsuite/gas/xgate/hilo.s`
Purpose: `%hi/%lo` modifier coverage for XGATE constants, fixups, and relocations. Important symbols: `hiTest*`, `loTest*`, `symValue`, absolute alias `test = 0xff88`. Dependencies/integration: tests modifier behavior on literals, local equates, and relocatable symbols. Risks/study: good focused reference for split-immediate handling.

## `sources/binutils-gdb/gas/testsuite/gas/xgate/insns.s`
Purpose: mixed control-flow/symbolic-immediate test for XGATE. Important symbols: `_start`, `Loop`, `Stop`, `test`, global `test2`, `.bss` symbol `block`; includes immediate references like `#block+1024`, `#24+_start-44`. Dependencies/integration: stresses symbol arithmetic, branching, and section references. Risks/study: useful smaller counterpart to `all_insns.s` with more reloc-style expressions.

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/allinsn.s`
Purpose: very broad positive opcode/addressing coverage for xstormy16. Important symbols: many global entry labels grouped by operand class (`movlmemimm`, `movgrgrii`, `bccgrgr`, etc.); includes memory modes, register halves, immediates, branches, calls, indexed external-symbol forms, and special instructions. Dependencies/integration: master assembler acceptance corpus for xstormy16 opcode and addressing tables. Risks/study: extremely broad but largely flat; use section names as taxonomy for instruction families.

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/allinsn.sh`
Purpose: generated helper script to assemble `allinsn.s` and emit expected `.d` data from `objdump -dr`. Important symbols/configuration: takes optional gas build path, requires `as-new`, writes into `tmpdir`, uses `gentest`, escapes regex metacharacters with `sed`, and embeds the assembly source via here-doc. Dependencies/integration: depends on a build tree layout `../gas/as-new` and `../binutils/objdump`; produces testsuite comparison artifacts. Risks/study: machine-generated duplication means source and script can drift if one is hand-edited.

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/gcc.s`
Purpose: small syntax/relocation test matching GCC-emitted patterns. Important symbols: `mov.w r0,#-1`, `#0xFFFF`, `add r0,#some_external_symbol`, `mov.w r0,#some_external_symbol`. Dependencies/integration: validates assembler compatibility with compiler output and external-symbol immediates. Risks/study: especially relevant for sign/unsigned immediate equivalence and symbol-immediate relocation forms.

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/gcc.sh`
Purpose: helper script to regenerate `.d` output for `gcc.s`. Important symbols/configuration: same `gentest` structure as `allinsn.sh`, but embedded here-doc only includes three instructions and omits the fourth line visible in `gcc.s`. Dependencies/integration: depends on `as-new` and `objdump`. Risks/study: visible source/script mismatch suggests generated artifacts may intentionally represent a reduced testcase or may need synchronization.

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/reloc-1.s`
Purpose: relocation/data-directive coverage for xstormy16. Important symbols: `.hword/.word/.byte` references to `global`, `dglobal`, `dwglobal`, addends and differences like `global-.`; `dwglobal` is weak. Dependencies/integration: exercises reloc generation across widths, symbol binding kinds, and arithmetic expressions. Risks/study: useful ABI-focused file for relocation width/truncation behavior.

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/reloc-2.s`
Purpose: forward/global/local label relocation coverage across many operand classes. Important symbols: equate `fwd1 = 1`, global `global`, local `.L1`; tests operands in `inc`, `set1`, `bn`, `mov`, `jmpf`, conditional branches, and immediate arithmetic. Dependencies/integration: validates which operand positions accept relocatable expressions and forward refs. Risks/study: dense compatibility/reference file for expression handling on this target.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/abi.s`
Purpose: minimal Xtensa ABI smoke input. Important symbols: only `.text`. Dependencies/integration: likely used to verify default object/section behavior. Risks/study: placeholder-level testcase with almost no opcode content.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-2.s`
Purpose: tests automatic literal pool placement over a long distance. Important symbols: global `_start`, forward jump `j 1f`, `.rep 33000` of `movi a2, 0xf03df03d`, label `1`, `ret`. Dependencies/integration: stresses Xtensa literal-pool insertion/relaxation when many literal-requiring instructions appear before control rejoins. Risks/study: range and pool-placement behavior are the core concern.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-3.s`
Purpose: tests literal pool generation for `l32r` from data symbol `a`. Important symbols: `.data` symbol `a`, `.word 0x12345678`, `.text l32r a2, a`. Dependencies/integration: validates auto literal/pcrel handling from a data-section address. Risks/study: compact target-symbol literal-load case.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-4.s`
Purpose: tests automatic literal support in `.init` and `.fini` sections. Important symbols: explicit `.literal a, ...` and `.literal b, ...`, `movi` in each section. Dependencies/integration: checks whether non-`.text` executable sections get proper literal-pool treatment. Risks/study: section-specific behavior is the key edge.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-first1.s`
Purpose: explicit-first-literal test. Important symbols: label `f`, literal label `.L0`, `l32r a2, .L0`. Dependencies/integration: likely tests behavior when first frag is a literal rather than code. Risks/study: compare with `auto-litpools-first2.s`.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-first2.s`
Purpose: counterpart test where function starts with prologue/code before literal-requiring instruction. Important symbols: `f`, `addi a1,a1,-16`, `movi a2, 0x20170331`. Dependencies/integration: checks auto literal generation when first frag is ordinary code. Risks/study: useful for first-fragment alignment/pool heuristics.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools.s`
Purpose: large-distance literal pool/relaxation test with explicit literals. Important symbols: `.literal .L0/.L1`, function `f`, `l32r` before and after `.rep 44000`. Dependencies/integration: stresses whether assembler inserts or reuses pools correctly over large code spans. Risks/study: classic long-range literal-load testcase.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/entry_align.s`
Purpose: alignment-sensitive test for `entry` instruction placement. Important symbols: `_nop.n`, label `l4`, `entry a5,16`, `_mov.n a4,a5`. Dependencies/integration: tests assembler transformations/alignment around Xtensa entry sequences. Risks/study: compare with misaligned variants to understand automatic fixups.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/entry_misalign.s`
Purpose: misalignment test using `_entry` pseudo/opcode spelling. Important symbols: same pattern as `entry_align.s` but `_entry`. Dependencies/integration: likely checks transformed vs raw encoding behavior under misalignment. Risks/study: filename suggests expected special handling or diagnostics outside this snippet.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/entry_misalign2.s`
Purpose: misalignment test with `.begin no-transform` to disable assembler rewriting. Important symbols: `nop.n`, `entry a5,16`, `mov.n a4,a5`, `.end no-transform`. Dependencies/integration: isolates raw instruction placement without relaxation/transform help. Risks/study: useful for distinguishing frontend transform logic from backend encoding rules.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/err-pcrel.s`
Purpose: negative test for forbidden `@pcrel` reloc usage. Important symbols/configuration: DejaGnu expects “relocation not allowed” for branch/immediate uses and “relocations do not fit” for `.short foo@pcrel`. Dependencies/integration: validates relocation-class restrictions in Xtensa backend. Risks/study: concise high-signal diagnostics testcase.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/first_frag_align.s`
Purpose: tests first-fragment alignment with `entry`. Important symbols: `.align 4`, `f1`, `entry a1, 32`, `retw`. Dependencies/integration: alignment before first real instruction can affect relaxation and code density. Risks/study: small structural testcase for layout logic.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/init-fini-literals.s`
Purpose: tests explicit `.literal_position` handling in `.init` and `.fini`. Important symbols: `.LC0..LC3`, relocations `init@PLT`/`fini@PLT`, paired `l32r` loads. Dependencies/integration: exercises literal pool anchoring and PLT reloc support in special sections. Risks/study: good ABI/tooling reference for section-local literals.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/j_too_far.s`
Purpose: long-range jump test. Important symbols: `entry a5,16`, `j too_far`, `.fill 150000`, label `too_far`. Dependencies/integration: stresses jump relaxation or diagnostic generation when target exceeds direct jump reach. Risks/study: pure range testcase.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/jlong.s`
Purpose: tests long-jump syntax `j.l` across sections. Important symbols: `.text.1`, `.text.2`, `.Lfar`, `.Lnear`, registers `a8/a9`. Dependencies/integration: validates explicit long-jump encoding and cross-section relocation behavior. Risks/study: useful for comparing automatic longcall relaxation vs explicit long form.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/loc.s`
Purpose: debug line directive coverage with large spacing. Important symbols: `.file 1 "loc.s"`, `.loc 1 3`, `.loc 1 5`, `.space 40000`. Dependencies/integration: exercises dwarf line-table emission across large address deltas. Risks/study: relevant to later `write.c` debug-frag handling.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/loop-relax.s`
Purpose: substantial relaxation test mixing loops, literals, alignment, and branches. Important symbols: constants `foo/bar/baz/qux`, function `main`, nested `loop` constructs, duplicated local label `3`, `.literal_position`, `.Lloop_end`. Dependencies/integration: stresses Xtensa loop relaxation, literal placement, branch resolution, and label reuse. Risks/study: dense multi-feature testcase; good for understanding interplay between relax passes and layout-sensitive instructions.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/loop_align.s`
Purpose: alignment-sensitive loop instruction test. Important symbols: `l4`, `loop a5,l5`, `_mov.n a4,a5`, `l5`. Dependencies/integration: checks placement/encoding around loop setup. Risks/study: compare with misaligned version to see automatic correction behavior.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/loop_misalign.s`
Purpose: misalignment test using `_loop`. Important symbols: `l4`, `_loop a5,l5`, `_mov.n a4,a5`, `l5`. Dependencies/integration: likely exercises raw misaligned encoding path. Risks/study: counterpart to aligned loop testcase.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/pcrel.s`
Purpose: positive `@pcrel` relocation emission test. Important symbols: global `foo`, literal `.Lit0`, local labels `1`, `.L2`; uses `.word/.long/.4byte` with `@pcrel`. Dependencies/integration: validates allowed PC-relative relocation generation in data/literal contexts. Risks/study: complements `err-pcrel.s` by showing accepted forms.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/short_branch_offset.s`
Purpose: boundary test for short branch displacement. Important symbols: `bnez.n a2, .Lplus68`, followed by padding nops to target label. Dependencies/integration: checks exact reach computation for narrow branch encoding. Risks/study: off-by-one sensitive.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/text-section-literals-1.s`
Purpose: literal-in-text-section behavior test using `.init`/`.fini`. Important symbols: `.literal a/b` plus `movi`. Dependencies/integration: similar to `auto-litpools-4.s`, focused on section literal handling. Risks/study: useful when debugging literal section policy.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/text-section-literals-2.s`
Purpose: minimal `.text` literal directive acceptance test. Important symbols: `.literal .L0, 0x12345678`. Dependencies/integration: checks literal emission in normal text section. Risks/study: no consumer instruction, so it isolates directive handling.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/text-section-literals-3.s`
Purpose: text-section literal auto-generation via `movi`. Important symbols: function `foo`, `movi a2, 0x12345678`. Dependencies/integration: likely checks whether assembler creates needed literal support in plain text. Risks/study: contrasts explicit `.literal` with auto-generated case.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/text-section-literals-4.s`
Purpose: text-section relocation/call smoke test. Important symbols: `foo`, `call0 bar`. Dependencies/integration: likely used with literal/relaxation policy tests because calls may trigger trampolines or longcall handling. Risks/study: minimal by itself.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/trampoline-2.s`
Purpose: large-range trampoline generation stress test with many conditional branches to one label. Important symbols: repeated `.rep 4000 bnez a2,.L1`, huge nop gaps, `.L1: j .L1`. Dependencies/integration: exercises branch trampoline insertion over very large distances. Risks/study: size-heavy testcase for relaxation scalability and correctness.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/trampoline.s`
Purpose: comprehensive trampoline/long-jump stress test. Important symbols: forward labels `1/2/3/4/5/6`, repeated large `.rep` bodies, self-loops, and boundary-sized nop regions. Dependencies/integration: validates automatic trampoline insertion for multiple jump patterns and distances. Risks/study: important relaxation stress input; multiple far-control edges coexist.

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/weak-call.s`
Purpose: weak-symbol call handling test under `.begin no-longcalls`. Important symbols: weak defs `weakdef`, `weakref`; `call8` before and after label definition. Dependencies/integration: checks how assembler treats weak call targets without longcall expansion. Risks/study: ABI-facing symbol-binding edge case.

## `sources/binutils-gdb/gas/testsuite/gas/z80/arith.s`
Purpose: broad Z80 arithmetic/logic opcode coverage. Important symbols/configuration: `.org 0`; covers 8-bit ALU ops with registers, `(hl)`, `(ix+d)`, `(iy+d)`, immediates, plus 16-bit `add/adc/sbc/inc/dec` on `hl/ix/iy/sp`. Dependencies/integration: tests core Z80 parser/encoder breadth. Risks/study: foundational reference for arithmetic operand forms.

## `sources/binutils-gdb/gas/testsuite/gas/z80/atend.s`
Purpose: tests `equ` symbol definition after use and `END` handling. Important symbols: `offsetAtStart`, forward `offsetAtEnd`, `LD A,(IX + offsetAtEnd)`, trailing `END`. Dependencies/integration: checks symbol resolution order and expression handling at end of source. Risks/study: good parser/resolution edge case.

## `sources/binutils-gdb/gas/testsuite/gas/z80/bit.s`
Purpose: exhaustive Z80 bit/res/set opcode coverage. Important symbols/configuration: `.org 0`; enumerates bits `0..7` across registers, `(hl)`, `(ix+5)`, `(iy+5)` for `bit`, `res`, `set`. Dependencies/integration: strong opcode table coverage. Risks/study: repetitive but high-value when auditing prefix encoding logic.

## `sources/binutils-gdb/gas/testsuite/gas/z80/block.s`
Purpose: block instruction coverage. Important symbols: `ldi/ldir/ldd/lddr`, `cpi/cpir/cpd/cpdr`, `outi/otir/outd/otdr`, `ini/inir/ind/indr`. Dependencies/integration: validates ED-prefixed block opcodes. Risks/study: compact checklist for block-transfer and block-I/O mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/z80/branch.s`
Purpose: broad branch/control-transfer coverage. Important symbols: local label `2`; tests `jp/jr/call/djnz/ret/reti/retn/rst` with conditions and indexed indirect jumps. Dependencies/integration: parser/encoder coverage for branch families and relative-label syntax (`2b`). Risks/study: helpful reference for condition mnemonic set and local numeric labels.

## `sources/binutils-gdb/gas/testsuite/gas/z80/colonless.s`
Purpose: parser test for colonless labels, local labels, `equ/defl`, and `.end`. Important symbols: `start`, `.L_next`, `.L_xx`, `label`, `finish`, `temp`, `temp1`. Dependencies/integration: validates permissive label syntax and redefinition forms. Risks/study: good frontend grammar edge testcase.

## `sources/binutils-gdb/gas/testsuite/gas/z80/data.s`
Purpose: data-directive coverage for Z80 syntax aliases. Important symbols: `.db/.d24/.d32/def24/def32/defb/defm/defs/defw/.ds/.dw`. Dependencies/integration: exercises numeric width emission, strings, and storage reservation. Risks/study: no relocations; useful for assembler directive compatibility.

## `sources/binutils-gdb/gas/testsuite/gas/z80/djnz-backf.s`
Purpose: backward-range `djnz` smoke/boundary test. Important symbols: global `label1`, `.space 126`, `djnz label1`. Dependencies/integration: checks relative branch displacement encoding near range limit. Risks/study: small but off-by-one relevant.

## `sources/binutils-gdb/gas/testsuite/gas/z80/dollar.s`
Purpose: dollar-local label parsing/resolution test. Important symbols: `_label1`, `_label2`, `.L_label3`, labels `100$` and `110$`. Dependencies/integration: validates numbered dollar labels and scope rules. Risks/study: useful for parser compatibility with assemblers using `$` locals.

## `sources/binutils-gdb/gas/testsuite/gas/z80/equ.s`
Purpose: expression folding and `.equ` value computation test. Important symbols: `_start`, `lab0..lab3`; uses unary negation and double bitwise not. Dependencies/integration: checks absolute expression evaluation and self-referential layout calculations. Risks/study: compact expression-engine testcase.

## `sources/binutils-gdb/gas/testsuite/gas/z80/ez80_adl_all.s`
Purpose: exhaustive eZ80 ADL-mode instruction coverage plus standard Z80 subset. Important symbols/configuration: `.org 0`; adds ADL-only addressing widths, `lea/pea/in0/out0/mlt/stmix/rsmix`, index-register halves, ADL-only `ld i,hl`, `ld mb,a`, then a large standard-instruction matrix with 24-bit addresses. Dependencies/integration: major acceptance corpus for eZ80 ADL parser and encoder. Risks/study: dense but essential for distinguishing ADL extensions from plain Z80 behavior.

## `sources/binutils-gdb/gas/testsuite/gas/z80/ez80_isuf.s`
Purpose: suffix-form coverage for eZ80 short/long/immediate address-size selection. Important symbols: `VALUE`, suffix families `.s/.l/.is/.il/.sis/.lis/.sil/.lil` across `call/jp/ld`. Dependencies/integration: validates suffix parsing and operand-size mode selection. Risks/study: high-signal reference for eZ80 suffix taxonomy.

## `sources/binutils-gdb/gas/testsuite/gas/z80/ez80_pref_dis.s`
Purpose: disassembler test data for eZ80 memory mode prefixes. Important symbols: raw `.db` sequences for prefixes `0x40/0x49/0x52/0x5b`. Dependencies/integration: aimed at objdump/disassembler rather than assembler semantics. Risks/study: opaque without expected output, but clearly binary-prefix oriented.

## `sources/binutils-gdb/gas/testsuite/gas/z80/ez80_z80_all.s`
Purpose: exhaustive eZ80 instruction coverage while using 16-bit/Z80-style addresses for standard ops. Important symbols/configuration: similar extended feature set to `ez80_adl_all.s` but standard-address operands are `0x1234`, not 24-bit. Dependencies/integration: separates eZ80 ISA support from ADL address-width mode. Risks/study: compare against ADL file to isolate mode-specific encoding differences.

## `sources/binutils-gdb/gas/testsuite/gas/z80/fp_math48.s`
Purpose: floating constant encoding test for Math48 48-bit format. Important symbols: many `.float` constants, including documented byte comments for library-known values and extremes. Dependencies/integration: validates target-specific floating parser/encoder and special constant handling. Risks/study: comments provide expected binary intuition; excellent ABI-format reference.

## `sources/binutils-gdb/gas/testsuite/gas/z80/fp_zeda32.s`
Purpose: floating constant encoding test for Zeda32-style format. Important symbols: `.float` values for mathematical constants, `+inf`, `-inf`, `NaN`, and min/max normal extremes. Dependencies/integration: covers special IEEE-like textual constants and target float emission. Risks/study: valuable for special-value parsing coverage.

## `sources/binutils-gdb/gas/testsuite/gas/z80/gbz80_all.s`
Purpose: exhaustive Game Boy Z80 opcode coverage. Important symbols/configuration: `.org 0`; enumerates GB-specific opcode set including `stop`, `ldi/ldd` aliases, `ldh`, `ldhl`, CB-prefixed rotate/bit/res/set matrix, and placeholder comments for unavailable opcodes. Dependencies/integration: validates GBZ80 backend mnemonic set distinct from full Z80. Risks/study: comments marking `;xx` and `nop ;CB prefix` indicate deliberate opcode gaps/aliases.

## `sources/binutils-gdb/gas/testsuite/gas/z80/ill_op.s`
Purpose: negative test for unsupported syntax `LD HL,(SP+0)`. Dependencies/integration: parser rejection case. Risks/study: one-instruction invalid-form test.

## `sources/binutils-gdb/gas/testsuite/gas/z80/ill_ops.s`
Purpose: negative matrix for invalid load operand combinations. Important symbols: `.bss` symbol `var`; invalid loads involving `(var)`, `(bc)`, `(de)`, immediate/memory mixups. Dependencies/integration: validates operand-class checking, not mnemonic recognition. Risks/study: good source when auditing error paths for `ld`.

## `sources/binutils-gdb/gas/testsuite/gas/z80/inout.s`
Purpose: Z80 input/output instruction coverage. Important symbols/configuration: `.org 0`; `in a,(0x76)`, register `in` forms, `out (0x76),a`, and port-through-`(c)` outputs. Dependencies/integration: tests I/O operand parsing and ED-prefixed forms. Risks/study: compact I/O syntax reference.

## `sources/binutils-gdb/gas/testsuite/gas/z80/jr-backf.s`
Purpose: backward conditional `jr` boundary test. Important symbols: globals `start`, `dest`; gap of `.space 126`, then `jr z,start`. Dependencies/integration: range/encoding check for relative jump. Risks/study: off-by-one useful.

## `sources/binutils-gdb/gas/testsuite/gas/z80/jr-forwf.s`
Purpose: forward conditional `jr` boundary test. Important symbols: `start`, global `dest`, `.space 128`, `jr c,dest`. Dependencies/integration: forward reach computation test. Risks/study: complements backward case.

## `sources/binutils-gdb/gas/testsuite/gas/z80/ld-group.s`
Purpose: broad Z80 load-group coverage for 8-bit and 16-bit `ld`, `push`, `pop`. Important symbols/configuration: `.org 0`; covers register/memory/immediate/indexed/addressed loads and stack-related forms. Dependencies/integration: one of the main opcode family coverage files. Risks/study: good targeted reference for load instruction matrix.

## `sources/binutils-gdb/gas/testsuite/gas/z80/misc.s`
Purpose: miscellaneous opcode coverage for exchange, flag, and CPU-control instructions. Important symbols: `ex`, `daa/cpl/neg/ccf/scf`, `nop/halt/di/ei/im`. Dependencies/integration: parser/encoder smoke test for smaller instruction families. Risks/study: compact reference.

## `sources/binutils-gdb/gas/testsuite/gas/z80/offset.s`
Purpose: offset/displacement syntax and relative-branch coverage. Important symbols: labels `10`, `1`, `2`, `3`; `ix/iy` displacements including `-128` and `+127`, `djnz`, multiple `jr` variants, and `.balign 0x80`. Dependencies/integration: checks signed displacement limits and label arithmetic. Risks/study: useful edge-case file for index displacement encoding.

## `sources/binutils-gdb/gas/testsuite/gas/z80/pr28791.s`
Purpose: regression test for PR28791 around unary operators/immediate truncation. Important symbols: variants `~0xe6`, `-0xe6`, `!0xe6`, `~0`, `-7`, `~0x1234`. Dependencies/integration: targets expression evaluator plus immediate fit rules. Risks/study: narrow but important if unary expression parsing changes.

## `sources/binutils-gdb/gas/testsuite/gas/z80/quotes.s`
Purpose: string and character constant parsing test. Important symbols: `laf`, `af0`; mixed quotes and escapes in `defb`, char constant `'9'+1`, `ex af,af'`. Dependencies/integration: frontend lexer/parser coverage. Risks/study: especially useful for quote-escaping corner cases.

## `sources/binutils-gdb/gas/testsuite/gas/z80/r800_extra.s`
Purpose: R800 extension opcode coverage. Important symbols: `in f,(c)`, `mulub`, `muluw`. Dependencies/integration: validates backend support for R800-only instructions/register constraints. Risks/study: tiny extension-specific testcase.

## `sources/binutils-gdb/gas/testsuite/gas/z80/redef.s`
Purpose: `defl` redefinition behavior test. Important symbols: `_start`, repeated `x: defl .-_start` with `.long x` after `.balign 4`. Dependencies/integration: checks mutable-symbol redefinition semantics. Risks/study: useful for symbol table/update logic.

## `sources/binutils-gdb/gas/testsuite/gas/z80/rotate.s`
Purpose: rotate/shift opcode coverage. Important symbols/configuration: `.org 0`; includes `rlc/rrc/rl/rr/sla/sra/srl` over registers, `(hl)`, `(ix+d)`, `(iy+d)`, plus accumulator-only forms and `rld/rrd`. Dependencies/integration: tests CB/DD/FD prefixed rotate family. Risks/study: solid focused coverage.

## `sources/binutils-gdb/gas/testsuite/gas/z80/sdcc.s`
Purpose: compatibility test for SDCC-emitted Z80 syntax under `.optsdcc -mz80`. Important symbols/configuration: `.module`, `.area` sections, double-colon labels, hash-prefixed immediates, indexed syntax `5 (ix)`, local labels like `00000$`, and `_finish::`. Dependencies/integration: validates the `-sdcc` parsing mode and compiler-output compatibility. Risks/study: high-value frontend syntax testcase distinct from normal GAS style.

## `sources/binutils-gdb/gas/testsuite/gas/z80/set.s`
Purpose: `.set` directive and repeated reassignment test. Important symbols: `_start`, symbol `x`, local labels `.L_xx/.L_yy`. Dependencies/integration: checks `.set` behavior with changing absolute values. Risks/study: complements `equ`/`redef` files.

## `sources/binutils-gdb/gas/testsuite/gas/z80/strings.s`
Purpose: string directive coverage and escape parsing. Important symbols: `.db`, `DEFB`, `DEFM`, `DB`, `.ascii`, `.asciz`, `.string` with escapes. Dependencies/integration: lexer/parser plus data emission coverage across directive aliases. Risks/study: compact text-data reference.

## `sources/binutils-gdb/gas/testsuite/gas/z80/suffix.s`
Purpose: numeric literal suffix parsing test. Important symbols: label `1010`; literals with `B/b/Q/q/O/o/D/d/H/h/f` suffixes. Dependencies/integration: validates radix and local-forward-suffix parsing ambiguities. Risks/study: especially relevant because `f` can also denote forward numeric labels in some assemblers.

## `sources/binutils-gdb/gas/testsuite/gas/z80/unsup_regs.s`
Purpose: conditional coverage for optional/unsupported register features. Important symbols/configuration: `.ifdef NO_XYHL/NO_REG_F/NO_INDEX/NO_REG_R/NO_REG_I`, `.ifndef EZ80`, `.assume ADL=1/0`, labels named after registers. Dependencies/integration: tests conditional assembly paths for targets lacking certain register classes or modes. Risks/study: behavior depends heavily on predefines; useful for portability boundary checks.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z180.s`
Purpose: Z180 extension coverage. Important symbols/configuration: `.org 0`; includes `in0/out0`, `mlt`, `tst`, `tstio`, `slp`, and extra block I/O ops. Dependencies/integration: validates Z180-only opcode support. Risks/study: small focused extension corpus.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_doc.s`
Purpose: large standard Z80 opcode coverage, likely documentation/reference oriented. Important symbols/configuration: `.org 0`; enumerates most classic Z80 instructions and operand forms. Dependencies/integration: broad parser/encoder smoke corpus. Risks/study: overlaps other files heavily; best used as a general opcode catalog.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_ii8.s`
Purpose: coverage for IX/IY high/low byte pseudo-register operations. Important symbols/configuration: `.org 0`; tests loads, arithmetic, and logic involving `ixh/ixl/iyh/iyl`. Dependencies/integration: validates extended register-half syntax handling. Risks/study: focused subset extracted from larger eZ80/Z80N corpora.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_in_f_c.s`
Purpose: minimal test for `in f,(c)` acceptance. Dependencies/integration: checks support for uncommon/extension register form. Risks/study: tiny smoke/regression input.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_op_ii_ld.s`
Purpose: coverage for uncommon indexed-memory rotate/bit ops that also load result into a register. Important symbols/configuration: `.org 0`; exhaustive matrix over `RLC/RRC/RL/RR/SLA/SRA/SLI/SRL/RES/SET` on `(ix+8)`/`(iy+8)` with destination registers `a..l`. Dependencies/integration: important for DD/FD CB-prefixed op encodings with destination register field. Risks/study: high-value niche encoding testcase.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_out_c_0.s`
Purpose: minimal test for `out (c),0`. Dependencies/integration: uncommon syntax acceptance/regression case. Risks/study: tiny but useful for operand-class handling.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_reloc.s`
Purpose: relocation and shifted-symbol-expression coverage for Z80 backend. Important symbols: global `glb_proc`, `data8/16/24/32`, local `.L_proc/.L_label`, expressions like `>> 8`, `& 0xff`, `.d24/.d32`, `djnz start`. Dependencies/integration: stresses relocation generation across byte-sliced symbol references and mixed data widths. Risks/study: strong ABI/tooling testcase for reloc truncation and symbol arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_sli.s`
Purpose: coverage for `SLI/SLL` instruction aliases. Important symbols/configuration: `.org 0`; tests register, `(hl)`, `(ix+d)`, `(iy+d)` forms. Dependencies/integration: validates alias mapping and encoding. Risks/study: small focused alias testcase.

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80n_all.s`
Purpose: exhaustive Z80N coverage including base Z80, IX/IY byte regs, weird indexed load-result ops, SLI aliases, and Next-specific instructions. Important symbols/configuration: `.org 0`; adds `ldix/ldws/ldirx/lddx/...`, `swapnib`, `mirror`, `nextreg`, `pixeldn`, `test`, bit shifts on `de`, `jp (c)`, `push immediate`, plus aliases `mlt`, `swap`, `tst`. Dependencies/integration: main acceptance corpus for Z80N backend extensions. Risks/study: dense but essential for distinguishing Z80N-only surface area.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/calr-backf.s`
Purpose: backward-range `calr` test. Important symbols: `dest`, `.space 4092`, `calr dest`. Dependencies/integration: checks relative call displacement near boundary. Risks/study: off-by-one relevant.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/calr-forwf.s`
Purpose: forward-range `calr` boundary test. Important symbols: `calr dest`, `.space 4098`, `dest`. Dependencies/integration: tests max forward reach. Risks/study: pairs with backward case.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/calr.s`
Purpose: mixed `calr` range/label interaction test. Important symbols: `label1/label2/label3`, `.space 4088`. Dependencies/integration: validates multiple relative calls in one region, including backward call after spacing. Risks/study: compact reach-and-label regression input.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/ctrl-names.s`
Purpose: control-register name parsing/case-insensitivity test. Important symbols: `fcw`, `refresh`, `psapseg`, `psapoff`, `psap`, `nspseg`, `nspoff`, `nsp`; each in lower and upper case with both `ldctl` directions. Dependencies/integration: validates named control register table and case folding. Risks/study: good frontend name-resolution reference.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/dec.s`
Purpose: positive range-end test for `decb` and `dec` immediate counts. Important symbols: `decb rl0,#16`, `dec r0,#16`. Dependencies/integration: checks upper accepted bound. Risks/study: compare with failing `*f.s` variants.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/decbf.s`
Purpose: negative immediate-range test for `decb rl0,#17`. Dependencies/integration: should reject count above supported bound. Risks/study: paired boundary failure case.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/decf.s`
Purpose: negative immediate-range test for `dec r0,#17`. Dependencies/integration: checks word-register variant of same bound. Risks/study: complements `dec.s`.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/djnz-backf.s`
Purpose: backward-range test for byte `dbjnz`. Important symbols: global `label1`, `.space 252`, `dbjnz rl0,label1`. Dependencies/integration: relative branch boundary coverage. Risks/study: focused range testcase.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/djnz-backf2.s`
Purpose: backward-range test for word `djnz`. Important symbols: global `label1`, `.space 252`, `djnz r0,label1`. Dependencies/integration: companion to byte form. Risks/study: useful to compare reach rules if they differ.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/djnz.s`
Purpose: mixed `djnz/dbjnz` coverage with forward/backward spacing. Important symbols: global `label1`, local `label2`, two `.space 248` regions. Dependencies/integration: checks accepted branch ranges for both variants in both positions. Risks/study: broader companion to the tighter boundary files.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/eidi.s`
Purpose: positive coverage for interrupt enable/disable operand spellings and case-insensitivity. Important symbols: `ei/di` with `all/both/vi/nvi` and comma-separated `vi,nvi` permutations, plus uppercase forms. Dependencies/integration: validates keyword parsing and alias handling. Risks/study: frontend operand-name testcase.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/eidif.s`
Purpose: negative test for invalid `ei/di` operand `bla`. Important symbols: trailing comments mark invalid intent. Dependencies/integration: parser rejection case. Risks/study: simple keyword-validation guard.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/inc.s`
Purpose: positive range-end test for `incb` and `inc` counts. Important symbols: `incb rl0,#16`, `inc r0,#16`. Dependencies/integration: accepted upper-bound coverage. Risks/study: compare with failing variants.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/incbf.s`
Purpose: negative range test for `incb rl0,#17`. Dependencies/integration: checks immediate validation. Risks/study: compact boundary failure.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/incf.s`
Purpose: negative range test for `inc r0,#17`. Dependencies/integration: companion to `inc.s`. Risks/study: straightforward.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/inout.s`
Purpose: exhaustive Z8K I/O instruction coverage. Important symbols: wide matrix of `in/inb/ind/indb/indr/indrb/ini/inib/inir/inirb`, `out/outb/outd/...`, and segmented `sin/sind/...`, `sout/...` forms across many register combinations. Dependencies/integration: major parser/encoder corpus for complex I/O addressing modes and string-like transfers. Risks/study: dense and repetitive; valuable for validating operand-class permutations.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/jmp-cc.s`
Purpose: condition-code alias/case/whitespace parsing test for `jr/jp`. Important symbols: target `dd`; covers many synonyms (`f`, `lt`, `ule`, `ov/pe`, `c/ult`, `nc/uge`, bare `jr dd`). Dependencies/integration: validates condition-name table, alias parsing, and permissive whitespace handling. Risks/study: frontend grammar-focused rather than range-focused.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/jr-back.s`
Purpose: repeated backward `jr t,start` coverage. Important symbols: global `start`, `.space 248`, three repeated jumps. Dependencies/integration: relative branch encoding/regression smoke test. Risks/study: repetition may target stable output/disassembly patterns.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/jr-backf.s`
Purpose: backward-range boundary test for `jr`. Important symbols: global `start`, global `dest`, `.space 254`, `jr t,start`. Dependencies/integration: exact reach validation. Risks/study: off-by-one relevant.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/jr-forw.s`
Purpose: forward `jr` range test with near-maximum displacement. Important symbols: three `jr t,dest`, `.space 250`, global `dest`. Dependencies/integration: checks max displacement acceptance. Risks/study: good forward-boundary counterpart.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/jr-forwf.s`
Purpose: forward-range failure boundary test for `jr`. Important symbols: `start`, `.space 256`, global `dest`. Dependencies/integration: likely expects out-of-range externally. Risks/study: pure boundary case.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/ldk.s`
Purpose: positive boundary test for `ldk` immediate range. Important symbols: `ldk r0,#15` and `#0`. Dependencies/integration: accepted min/max-like cases for small literal load. Risks/study: compare with `ldkf.s`.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/ldkf.s`
Purpose: negative range test for `ldk r0,#16`. Dependencies/integration: validates upper bound enforcement. Risks/study: one-instruction failure case.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/reglabel.s`
Purpose: lexer/parser test that labels starting with register-like prefixes are still treated as symbols. Important symbols: many labels such as `sp_label`, `r0_label`, `rr0_label`, `rh0_label`, `rl0_label`, `r00_label`, each referenced by `lda r0,label`. Dependencies/integration: protects against tokenization ambiguities between register names and identifiers. Risks/study: high frontend value; comments note which names are not real registers.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/ret-cc.s`
Purpose: condition-code alias coverage for `ret`, including bare `ret`. Important symbols: many aliases and target label `dd` used afterward in `jr` instructions. Dependencies/integration: validates condition parser for returns. Risks/study: companion to `jmp-cc.s`.

## `sources/binutils-gdb/gas/testsuite/gas/z8k/translate-ops.s`
Purpose: translation instruction coverage under `.z8001`. Important symbols: `trdb/trdrb/trib/trirb/trtdb/trtdrb/trtib/trtirb` with `@rr` addressing and registers. Dependencies/integration: tests a specialized opcode family and architecture mode selection. Risks/study: compact but architecture-specific.

## `sources/binutils-gdb/gas/write.c`
Purpose: core GAS object-emission pipeline, covering fixup creation, relaxation, relocation preparation, debug-section compression, content writing, and final symbol-table emission. Important symbols/configuration: global state `finalize_syms`, `symbol_table_frozen`, `abs_section_sym`, `reloc_list`, `frags_chained`, `n_fixups`; key entry points include `fix_new[_exp]`, `generic_force_reloc`, `record_alignment`, `relax_segment`, `fixup_segment`, `write_relocs`, `write_contents`, and top-level `write_object_file`; many target hooks/macros (`TC_FORCE_RELOCATION*`, `md_apply_fix`, `md_convert_frag`, `TC_GENERIC_RELAX_TABLE`, `FINALIZE_SECTION_RELOCS`) control backend specialization. Dependencies/integration: tightly coupled to assembler core types (`fragS`, `fixS`, `symbolS`, `segment_info_type`), BFD sections/relocs/symbols, debug helpers (`dwarf2dbg`, `sframe`, `codeview`), and optional ELF/PE-specific attribute or build-note generation; this file is the bridge from parsed frags/fixups to final `.o`. Risks/study: very stateful and macro-driven, with subtle range/relaxation logic, special handling for broken-word tables, local-to-section-symbol relocation rewriting, and many architecture-specific escape hatches; for study, trace `write_object_file()` end-to-end, then drill into `fix_new_internal`, `relax_segment`, `fixup_segment`, and `write_relocs` as the main lifecycle.

## `sources/binutils-gdb/gas/write.h`
Purpose: public declarations and core data structures for the write/emission subsystem. Important symbols/configuration: fake-label constants `FAKE_LABEL_NAME`/`FAKE_LABEL_CHAR`; struct `fix` (`fixS`) with packed bitfields for relocation metadata, symbol pointers, offsets, dot-state, and backend extension slots; `struct reloc_list`; exported APIs such as `fix_new`, `fix_new_exp`, `write_object_file`, `relax_segment`, `number_to_chars_*`, and `as_bad_subtract`. Dependencies/integration: included by assembler core/backend code that needs to create fixups or participate in relaxation/output; layout must stay consistent with backend macros like `TC_FIX_TYPE` and `USING_CGEN`. Risks/study: `fixS` is central ABI-like internal state, so bitfield size changes are risky; read this header alongside `write.c` to understand what data backends are expected to populate and how fake/local labels are recognized.
