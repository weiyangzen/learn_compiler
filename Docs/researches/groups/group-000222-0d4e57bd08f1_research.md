## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp1.s`
ARM-state VFPv1 double-precision positive test defining `F`; it covers arithmetic, compare, conversion, ARM/VFP moves, load/store, register-field variation, and suffix placement. It exercises GAS ARM/VFP parsing and encoding only; study the deliberate `d0/r0` minimal encodings and the alignment `nop`s.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp1_t2.s`
Thumb-2 mirror of `vfp1.s` with `.syntax unified` and `.thumb`; key difference is explicit `IT` blocks around conditional VFP forms. Integration role is Thumb parser/encoder coverage, especially IT-compatibility and suffix placement.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp1xD.s`
Positive VFPv1xD single-precision file centered on `s` registers plus system-register moves (`fpsid`, `fpscr`, `fpexc`, `mvfr*`, `fpinst*`) and `vmrs/vmsr` aliases. It validates encoding/alias acceptance across single-precision-only configurations; main study point is the split between `s` and `x`/`d` load-store forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp1xD_t2.s`
Thumb-2 counterpart of `vfp1xD.s`; same opcode surface, but conditional cases are guarded with `IT`/`ITT`. It mainly checks Thumb conditionalization and parser acceptance of VFP/system-register forms, not runtime FP behavior.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp2.s`
Small ARM-mode VFPv2 extension test for register-pair transfer instructions `fmdrr`, `fmrrd`, `fmsrr`, and `fmrrs`. Purpose is encoder coverage of pair packing/unpacking and register-bit patterns using mixed `r5/r10`, `s15/s17`, and `d0/d15`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp2_t2.s`
Thumb-2 version of `vfp2.s`, keeping the same VFPv2 pair-transfer matrix under unified syntax. It isolates Thumb decoding/encoding for these extra transfer instructions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfpv2-ldr_immediate.s`
ARM unified-syntax literal-load test for VFPv2 where `vldr =imm` must stay literal because VFPv2 lacks the relevant `vmov` immediate forms. `.align` and `.pool` are the important controls; study that both `d` and `s` constants are intentionally non-convertible here.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfpv3-32drs.s`
Dense ARM unified-syntax VFPv3 file stressing access to higher `d` registers (`d18+`, `d31`) and mixed conversion/load/store/arithmetic forms. It targets 32-double-register encoding paths; the main risk surface is register-number bit packing for high registers.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfpv3-const-conv.s`
VFPv3 constant and integer-conversion coverage: `fconst{s,d}` plus half/long signed/unsigned conversion instructions. It is a parser/encoder matrix for newer VFPv3 mnemonics and immediate syntax, with no control-flow or runtime semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfpv3-ldr_immediate.s`
Literal-load conversion test for VFPv3, explicitly mixing constants that are and are not convertible into `vmov` immediates. `.pool`, `.align`, and the `PR 20067` zero-load case are the important fixtures.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfpv3xd-ldr_immediate.s`
Variant of the VFPv3 literal-load test for VFPv3xD, noting that double-precision `vmov` immediates are unavailable even when some single-precision cases are convertible. This isolates backend policy differences by ISA subset.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfpv3xd.s`
Minimal acceptance test proving double-precision load/store and load/store-multiple forms are allowed on a single-precision implementation variant. It is narrow but ABI/tooling-relevant because acceptance rules differ from arithmetic availability.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vldconst.s`
Large NEON/VFP literal-pool stress test using macros `vlxr`, `vlxreq`, and `vlxrmi` to cover many `s`/`d` registers and constants. It studies pool layout, deduplication, alignment, conditional forms, and little-endian reuse of 4-byte slots for 8-byte literals.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vldm.s`
Short unified-syntax positive test for `vldmia`/`vstmia` using `pc` as base without writeback. Integration role is acceptance/relocation coverage around unusual PC-based multiple loads/stores.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vldmw-bad.s`
Negative companion to `vldm.s`: it uses `pc!` writeback with `vldmia`/`vstmia`, which should be rejected. Study note: this is specifically about operand legality, not instruction encoding variety.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vldr.s`
Tiny positive test for `vldr d0, float` from a nearby labeled `.double`. It checks repeated reference handling and PC-relative literal addressing in a simple `.text`/`.align` layout.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vstr-bad.s`
Negative test for `vstr` using a symbol and explicit `[pc,#4]` form. Its role is to ensure invalid store addressing modes are diagnosed rather than silently reinterpreted.

## `sources/binutils-gdb/gas/testsuite/gas/arm/weakdef-1.s`
Thumb weak-definition test with `Weak` declared both `.globl` and `.weak`, branching to `Strong`, and `Strong` referencing `Random` and back to `Weak`. It exercises symbol binding and function metadata (`.thumb_func`, `.type`, `.size`) rather than instruction diversity.

## `sources/binutils-gdb/gas/testsuite/gas/arm/weakdef-2.s`
Symbol/relocation test for `adr`/`adrl` against strong and weak labels in ARM syntax. The important detail is how GAS emits relocations for self-references when symbol binding differs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/wince.s`
Windows CE/COFF-oriented ARM symbol test defining `.def` metadata and mixing branches and `ldr` symbol loads to global, local, and undefined labels. It is more about object-format symbol records and relocations than ARM execution semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/xscale.s`
Positive Intel XScale extension test covering `mia*`, `mar`, `mra`, `pld`, `ldrd/strd`, and `msr cpsr_ctl`. It validates optional ARM backend support for XScale mnemonics, condition codes, and addressing modes; alignment `nop`s support arm-aout expectations.

## `sources/binutils-gdb/gas/testsuite/gas/avr/avr-prop-1.s`
AVR section-layout/property test using `.org` and `.align` inside multiple executable sections. It focuses on assembler location-counter behavior and fill values rather than opcode coverage.

## `sources/binutils-gdb/gas/testsuite/gas/avr/gccisr-01.s`
Macro-driven AVR ISR test for `__gcc_isr`, probing automatic save/restore decisions through `__gcc_isr.n_pushed` across several usage patterns. The main study point is how instruction content changes inferred clobbers (`SREG`, zero register, temp, general registers).

## `sources/binutils-gdb/gas/testsuite/gas/avr/gccisr-02.s`
Smaller `__gcc_isr` coverage file for alternative register-usage patterns, especially `SREG` vs zero-register usage. It complements the previous case by checking push-count inference under different bodies.

## `sources/binutils-gdb/gas/testsuite/gas/avr/gccisr-03.s`
Minimal edge-case file with only `__gcc_isr 1`. Purpose is likely parser/diagnostic coverage for incomplete macro usage; visible content is intentionally sparse.

## `sources/binutils-gdb/gas/testsuite/gas/avr/large-debug-line-table.s`
Stress file for AVR `.loc`/line-table generation using `.rept 4000` and repeated `nop`s. Its integration role is debug-info scalability rather than instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/avr/link-relax-elf-flag.s`
Single-`nop` AVR ELF test input. The file exists mainly to trigger link-relax/ELF-flag behavior elsewhere in the testsuite, so visible source complexity is intentionally minimal.

## `sources/binutils-gdb/gas/testsuite/gas/avr/per-function-debugline.s`
AVR function body with explicit `.section .text.main`, symbol/type/size metadata, and stack-frame comments from compiler output. It exercises per-function debug-line emission and ordinary AVR prologue/epilogue encoding together.

## `sources/binutils-gdb/gas/testsuite/gas/avr/pr21621.s`
Regression file using `.subsection`/`.previous` around `cpse`, `lds`, `clc`, and `sec`. It targets location/layout bugs in mixed subsection assembly, not new AVR instruction encoding.

## `sources/binutils-gdb/gas/testsuite/gas/avr/pr25041.s`
Tiny regression for `lds`/`sts` at address `0x80`. It likely covers a boundary or relocation bug in absolute-memory operand handling.

## `sources/binutils-gdb/gas/testsuite/gas/avr/relax.s`
AVR relocation/relaxation test where data symbol `x` stores `L2 - L1`. It checks that symbol-difference expressions across code locations are represented correctly in object data.

## `sources/binutils-gdb/gas/testsuite/gas/avr/rmw.s`
Positive AVR read-modify-write instruction test for `xch`, `las`, `lac`, and `lat` through `Z`. Integration role is opcode acceptance plus ordinary function/debug metadata compatibility.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/allinsn16.s`
Macro-generated Blackfin raw `.dw` sweep over large 16-bit opcode spaces. This is binary-tooling-heavy: it bypasses mnemonic parsing to stress disassembly/acceptance of dense opcode ranges.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/arith_mode.s`
Focused Blackfin positive matrix for arithmetic mode qualifiers like `FU`, `IS`, `IU`, `T`, `TFU`, `S2RND`, `ISS2`, `IH`, and `W32`. It exists to pin parser acceptance of documented and some undocumented mode combinations.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/arithmetic.s`
Broader Blackfin arithmetic mnemonic suite: add/subtract, prescale, divide, `EXPADJ`, `MAX/MIN`, accumulator modifies, and multiply/MAC families. It is an assembler-syntax coverage file; the biggest study point is how many operations encode optional saturation/rounding modes.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/bit.s`
Compact positive test for Blackfin bit-manipulation mnemonics `bitclr/set/tgl/tst`, `deposit`, `extract`, `bitmux`, and `ones`. It checks parser case-insensitivity and operand-class handling.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/bit2.s`
Expanded matrix version of the bit-operation tests, systematically enumerating immediate values and register combinations. Integration role is exhaustive operand-form coverage, including negated `BITTST` and `X`/`Z` extension variants.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/cache.s`
Short positive file for Blackfin cache-control instructions `prefetch`, `flush`, `flushinv`, and `iflush` with indexed and post-increment addressing. Main risk area is operand/addressing acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/cache2.s`
Exhaustive cache-control matrix over all pointer registers and post-increment forms. It complements `cache.s` by covering the full operand namespace.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/control_code.s`
Positive Blackfin condition-code and status-bit test covering comparisons across data, pointer, and accumulator registers plus `CC` moves and negation. It exercises a wide mix of status-register aliasing and signed/unsigned compare forms.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/control_code2.s`
More exhaustive control-code matrix, enumerating immediate ranges, `IU` variants, status-bit transfers, and boolean updates. It serves as parser/encoder coverage for the full CC/status-bit grammar.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/event.s`
Small event-management test for `IDLE`, `CSYNC`, `SSYNC`, `EMUEXCPT`, `CLI`, `STI`, `RAISE`, `EXCPT`, `TESTSET`, `NOP`, and `MNOP`. Key value is case-insensitive mnemonic coverage with minimal operands.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/event2.s`
Exhaustive event-management matrix, especially across several `CLI`/`STI` destination registers and all legal small immediates for `RAISE`/`EXCPT`. It reinforces operand legality boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/expected_comparison_errors.s`
Negative test containing illegal Blackfin comparison combinations, such as accumulator self-comparisons and mixed register classes. It ensures diagnostics fire for semantically unsupported compare operand types.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/expected_errors.s`
Large negative corpus for many Blackfin invalid forms: bad immediates, bad addressing scales, illegal parallel/resource combinations, and unsupported mode mixes. This is important parser-validation input because it covers cross-feature conflicts rather than single-opcode typos.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/expected_move_errors.s`
Targeted negative move test covering forbidden accumulator/data-register transfers and `LC1 = I0`. It narrows diagnosis coverage to move-class operand restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/flow.s`
Positive Blackfin control-flow suite covering jumps, calls, returns, `loop`, and `lsetup`, including labels and predictor hints. It validates branch syntax, loop-label grammar, and mixed PC-relative/immediate/register targets.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/flow2.s`
Expanded control-flow matrix for the same Blackfin branch/call/loop feature set, with many immediate ranges and label forms. It is especially useful for operand-range and label-resolution coverage.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/invalid_arith_mode.s`
Negative Blackfin file proving that certain arithmetic-mode qualifiers are rejected on specific instruction classes. The important study note is the explicit separation between parser-accepted and parser-forbidden mode combinations.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/line_number.s`
Very small Blackfin file mixing a parallel instruction and `ILLEGAL`. It likely exists to exercise listing/line-number handling around multi-slot instruction syntax.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/load.s`
Comprehensive Blackfin load-operand coverage: immediates, pointer/data loads, byte/halfword sign and zero extension, DAG registers, and displacement/addressing variants. This is a core parser/encoder matrix; note the many absolute and relative offset boundary examples.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/logical.s`
Compact logical-operations test for `and`, `or`, `xor`, `not`, `bxor`, and `bxorshift`. It focuses on case-insensitive parsing and accumulator-linked logical forms.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/logical2.s`
Exhaustive logical-operation matrix, including `BXORSHIFT`/`BXOR` forms writing both `CC` and low halves. It broadens operand coverage rather than adding new architectural features.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/loop.s`
Regression-style loop syntax test using label `bug` and a GOT relocation inside the loop body. It checks that symbolic loop labels interact cleanly with relocation syntax.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/loop2.s`
Same loop-label regression using a local-style label `.bug`. Purpose is parser coverage for dotted identifiers in `LOOP_BEGIN/END`.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/loop3.s`
Same loop regression again, but with `$bug` label syntax. It isolates acceptance of dollar-prefixed symbols in loop directives.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/loop_label.s`
Loop test using numeric local labels (`1f`) with `loop`, `loop_begin`, and `loop_end`. It verifies that numeric labels are legal loop identifiers and resolve consistently.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/loop_label2.s`
Companion to `loop_label.s` using a named local label `.Lfoo`. It checks the same loop-label plumbing with assembler-generated-style symbol names.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/loop_temps.s`
Large compiler-emitted Blackfin function `_filter_mem16` with nested hardware loops, many temporaries, stack slots, and MAC operations. It is valuable as realistic integration coverage for loop directives, DAG registers, and mixed parallel/MAC syntax under heavy codegen.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/misc.s`
Single-expression regression checking that `0 & 0xffff` parses correctly in `r0.l = ...`. This is a tiny constant-folding/parser correctness test.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/move.s`
Positive move-operations coverage across general, accumulator, system, halfword, byte, and conditional moves. It stresses register-class conversions and optional modes like `FU`, `IU`, and `S2RND`.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/move2.s`
Much larger move matrix systematically covering all register-class permutations, system registers, conditional moves, and byte/halfword extensions. It is key parser coverage for the Blackfin register namespace and move grammar.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/parallel.s`
Very dense parallel-instruction acceptance test mixing arithmetic/logical/MAC ops with loads, stores, and DAG updates using `||`. It primarily exercises hazard/resource rules and multi-slot syntax assembly.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/parallel2.s`
Second dense parallel matrix focused on moves, shifts/rotates, and memory operations issued in parallel. Study note: it broadens combination coverage rather than new standalone opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/parallel3.s`
Parallel vector/MAC/video-heavy Blackfin combinations, including packed arithmetic, search, and accumulator transfers. It is especially relevant for validating multi-issue resource allocation with specialized execution units.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/parallel4.s`
Parallel combinations for video/pixel instructions (`ALIGN*`, `BYTEOP*`, `SAA`, `BYTEUNPACK`) plus memory ops. This targets parser support for niche multimedia syntax in dual-issue form.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/parallel5.s`
Tiny BF537-specific parallel test gated by `--mcpu=bf537-0.2`. Its role is architectural feature gating for one exact parallel pattern.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/parallel_illegal.s`
Raw-word illegal parallel encodings expressed with `.dw`. This is binary-tooling-oriented negative input, useful for disassembler/diagnostic handling of forbidden slot combinations.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/pseudo.s`
Blackfin debug pseudo-op test for `DBG` and `DBGA` across many register classes and immediates. It focuses on pseudo-instruction parsing and object emission, not execution behavior.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/reloc.s`
Relocation-oriented Blackfin file mixing symbol loads, calls, and halfword-immediate symbol references in `.data` and `.text`. Key symbols `load_data*` and externals probe relocation selection for code and data references.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/resource_conflict.s`
Negative/edge-case parallel test for resource conflicts, such as writing the same register from both slots or incompatible load+compute pairings. It validates hazard diagnostics rather than individual opcode parsing.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/shift.s`
Positive Blackfin shift/rotate suite covering add-with-shift, logical/arithmetic shifts, pointer shifts, register-controlled shifts, and accumulator rotates. Main study point is the distinct syntax families: infix shifts, `ASHIFT`, `LSHIFT`, and `ROT`.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/shift2.s`
Expanded systematic matrix for Blackfin shift/rotate forms and immediates, including halfword, word, accumulator, pointer, and register-controlled variants. It is the exhaustive operand-range companion to `shift.s`.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/stack.s`
Positive stack-control test for push/pop single and multiple-register forms, `link`, and `unlink`. It checks register-class legality and frame-size encoding bounds.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/stack2.s`
Exhaustive stack-control matrix covering many `allreg` classes, grouped push/pop tuples, and `LINK` limits. Integration role is parser/encoder coverage for Blackfin stack and frame-management syntax.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/store.s`
Comprehensive Blackfin store-operand file for pointer/data/byte/halfword stores across many base registers and displacement forms. Like `load.s`, it is mainly about address-mode coverage and signed/unsigned offset boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/vector.s`
Compact positive suite for Blackfin vector arithmetic/search/pack instructions. It covers the major multimedia/vector mnemonics without the full operand combinatorics of `vector2.s`.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/vector2.s`
Exhaustive vector/video/MAC combination matrix for Blackfin, including dual and quad 16-bit ops, packed add/sub modes, shifts with vector flags, and search. It is one of the heaviest backend grammar tests, with risk concentrated in option-combination parsing.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/video.s`
Compact positive coverage of Blackfin video/pixel instructions such as `ALIGN*`, `BYTEOP*`, `BYTEPACK`, `SAA`, and `BYTEUNPACK`. It validates mnemonic families before the larger `video2.s` matrix.

## `sources/binutils-gdb/gas/testsuite/gas/bfin/video2.s`
Large operand matrix for video/pixel instructions, including reverse-order flags, truncation/rounding variants, and parallel fill patterns. Main study note: many instructions operate on register pairs, so pair ordering is the key encoding risk.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/alu-pseudoc.s`
Pseudo-C syntax test for eBPF ALU64 operations, endian conversions, sign-extension casts, `bswap`, unary negation, and immediate-vs-register forms. It validates the alternative frontend syntax rather than base opcode names.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/alu.s`
Canonical eBPF ALU64 mnemonic test (`add`, `sub`, `mul`, `div`, `or`, `and`, `lsh`, `rsh`, `mod`, `xor`, `mov`, `arsh`, `neg`, `end*`, `movs`, `bswap`). It is the direct assembler-syntax counterpart to `alu-pseudoc.s`.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/alu32-pseudoc.s`
Pseudo-C frontend coverage for 32-bit eBPF ALU operations using `w` registers. Key difference from ALU64 is width semantics and `w`-register syntax acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/alu32.s`
Canonical mnemonic coverage for eBPF ALU32 instructions such as `add32`, `mov32`, `neg32`, and `movs32`. It isolates 32-bit opcode encoding from the ALU64 forms.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/asm-extra-sym-1.s`
Single pseudo-C memory-reference line `r2 = *(u32*)(r1 + 8)`. This is a minimal parser case, likely aimed at symbol/operand-tokenization behavior around pseudo-C memory syntax.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/atomic-pseudoc.s`
Pseudo-C eBPF atomic operation test covering locked read-modify-write, fetch variants, compare-exchange, and exchange on 32/64-bit widths. It stresses width-sensitive frontend lowering and special-function-like pseudo-C spellings.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/atomic-v1.s`
Legacy eBPF atomic test for `xaddw`/`xadddw`. Its role is backward-compatibility coverage for older atomic mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/atomic.s`
Canonical eBPF atomic mnemonic coverage for add/and/or/xor, fetch variants, compare-exchange, and exchange in 32/64-bit widths. Main risk area is width/opcode selection from similar-looking mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/call.s`
Simple eBPF `call` test using immediate targets and a self-referential label `foo`. It checks displacement encoding, local label resolution, and negative immediate acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/comments-pseudoc.s`
Pseudo-C syntax comment-handling test mixing `#`, `/* ... */`, and `//` around ALU statements. It exists to ensure the pseudo-C lexer accepts all supported comment styles.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/comments.s`
Canonical-mnemonic version of the BPF comment lexer test. Same integration role, but against the normal instruction grammar.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/data.s`
Tiny data-section test using `.half`, `.word`, and `.dword`. It verifies BPF object emission for raw data sizes, not code generation.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/disp16-overflow-relax.s`
Negative overflow test for branch displacements in contexts where relaxation may apply. It ensures constant branch targets outside representable bounds still diagnose correctly.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/disp16-overflow.s`
Direct overflow test for 16-bit jump displacements like `jeq`/`jge` and `ja`. This is pure range-check validation.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/disp32-overflow.s`
Overflow test for 32-bit `call` immediates at signed/unsigned limits. It verifies exact boundary handling for large call targets.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/elf-relo-1.s`
ELF relocation test defining data symbols `foo`/`bar`, function `baz`, and using `lddw`, `mov`, and `call` against local/undefined symbols. It is ABI/object-format relevant because BPF relocation rules differ for `lddw`, direct data references, and calls.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/exit.s`
Single-instruction positive test for `exit`. It serves as minimal acceptance and encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/imm32-overflow.s`
Immediate-overflow test for ALU instructions with 32-bit immediate operands. It checks that boundary-sized constants are accepted or rejected precisely.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/indcall-1-pseudoc.s`
Pseudo-C indirect-call test loading `bar ll` into `r6`, calling with `callx`, and exiting. It validates pseudo-C lowering of 64-bit symbol immediates and register-indirect calls.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/indcall-1.s`
Canonical equivalent of the indirect-call test using `lddw %r6, bar` then `call %r6`. It targets the base instruction grammar for register-indirect calls.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/indcall-badoperand.s`
Negative test using `call %0`, which should fail operand validation. This isolates bad-register syntax diagnostics for indirect calls.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jcond-pseudoc.s`
Pseudo-C test for the `may_goto`/conditional pseudo-jump syntax with forward and backward numeric labels. It is mainly lexer/parser coverage for a nonstandard frontend construct.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jcond.s`
Canonical test for `jcond` with forward/backward local labels. It checks direct assembler support for the conditional pseudo-jump instruction.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jump-pseudoc.s`
Pseudo-C jump matrix covering unconditional `goto/gotol` and all signed/unsigned compare variants using immediate and register operands. This is the pseudo-C frontend equivalent of the core BPF branch suite.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jump-relax-ja.s`
Relaxation-focused test for `ja` vs long-form `jal`, mixing in-range constants, defined labels, undefined symbols, and out-of-range labels separated by `.space`. It is binary-tooling-relevant because it verifies when GAS may or may not rewrite jump width.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jump-relax-jump.s`
Relaxation test for conditional jumps, especially defined labels that start in range and labels made out of range with `.space`. It checks that only eligible symbol-based jumps are widened.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jump.s`
Canonical BPF jump matrix covering `ja`, relational branches, bit tests, signed comparisons, and `jal`. It is the base parser/encoder coverage file for branch opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jump32-pseudoc.s`
Pseudo-C matrix for eBPF JUMP32 conditional branches using `w` registers. It isolates 32-bit compare semantics in the alternate frontend syntax.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jump32.s`
Canonical mnemonic version of the JUMP32 test (`jeq32`, `jge32`, `jlt32`, etc.). It complements `jump.s` by validating width-specific branch encodings.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/lddw-pseudoc.s`
Pseudo-C syntax coverage for 64-bit immediate loads with `ll`, including negative and large constants. This is important because `ll` frontend parsing is distinct from regular `mov`.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/lddw.s`
Canonical `lddw` instruction coverage for 64-bit immediates. It validates base encoding of multiword immediate loads.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/mem-pseudoc.s`
Pseudo-C memory-access suite covering ABS/IND packet loads, normal loads/stores, sign-extending loads, immediate stores, width changes, and `r` vs `w` destinations. It is the main pseudo-C memory frontend matrix.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/mem.s`
Canonical mnemonic memory-access counterpart to `mem-pseudoc.s`, using `ldabs*`, `ldind*`, `ldx*`, `stx*`, and `st*`. Important study point is the mix of 16-bit signed offsets and width-specific opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/offset16-overflow.s`
Offset-overflow test for load/store 16-bit signed offsets at boundary and out-of-range values. It ensures correct diagnostics for memory addressing limits.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/regs-for-symbols-pseudoc.s`
Pseudo-C ambiguity test around identifiers like `w3`, `r3`, and symbol-like names in `goto`/`ll` contexts. It focuses on lexer disambiguation between registers and symbols.

## `sources/binutils-gdb/gas/testsuite/gas/bpf/spacing-pseudoc.s`
Pseudo-C spacing/lexing test proving flexible token boundaries such as `goto+1`, `goto1`, and `0xdeadbeefll`. This is all about frontend tokenization, not opcode semantics.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-aarch64-1.s`
AArch64 SFrame-positive test with `.cfi_sections .sframe`, a realistic callee-save prologue, many `.cfi_offset`s, and matching restores. It validates SFrame generation from standard CFA-offset and save/restore transitions.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-aarch64-2.s`
AArch64 SFrame test for `.cfi_negate_ra_state`, documenting pointer-authenticated return addresses. The visible goal is successful interpretation of PAC state changes by SFrame support.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-aarch64-3.s`
Backward-compatibility case using `.cfi_window_save` as a historical alias for `.cfi_negate_ra_state` in GCC output. It ensures AArch64 SFrame accepts older producer naming.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-aarch64-4.s`
AArch64 negative/warning-oriented test for `.cfi_negate_ra_state_with_pc`, which comments state SFrame does not yet support. It is about graceful parsing and controlled failure/warning behavior.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-aarch64-pac-ab-key-1.s`
AArch64 PAC key-frame test with `paciasp`/`pacibsp`, `.cfi_negate_ra_state`, and `.cfi_b_key_frame`. It exercises how SFrame tracks return-address signing mode and A/B-key selection.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-aarch64-ra-undefined-1.s`
AArch64 SFrame edge case where the return-address register becomes undefined via `.cfi_undefined 30`. It checks that RA-tracking transitions are handled sanely during epilogue modeling.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-1.s`
Minimal `.cfi_sections .sframe` smoke test with an empty procedure. It verifies basic SFrame section emission without complex unwind state.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-10.s`
Common SFrame test showing `.cfi_undefined` on non-interesting registers should be ignored for SFrame purposes. Its purpose is selective-skipping logic, not unwind richness.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-11.s`
Companion test for `.cfi_same_value` on non-interesting registers. It checks that these directives do not force SFrame FDE divergence.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-12.s`
Common SFrame test that emits `DW_CFA_GNU_args_size 0` via `.cfi_escape`. It ensures harmless zero-sized args records are ignored.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-13.s`
Simple `.cfi_signal_frame` test. The visible source is minimal; the purpose is acceptance of signal-frame marking under SFrame processing.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-1b.s`
Another minimal `.cfi_sections .sframe` smoke case. It likely exists to cover a variant test harness path while keeping source trivial.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-1c.s`
Same role as `common-1b.s`: minimal SFrame section emission with empty CFI procedure. There are no extra symbols or state changes.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-1d.s`
Empty-procedure SFrame smoke test without an explicit `.cfi_sections` directive. It likely checks default behavior when SFrame is requested externally.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-2.s`
Another empty-procedure common test. Visible source only establishes the simplest valid start/endproc envelope.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-3.s`
Test toggling `.cfi_sections .eh_frame` and then `.sframe` before a procedure. Its role is section-selection precedence for unwind outputs.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-4.s`
Common test for multiple `.cfi_def_cfa_offset` changes within one procedure. It exercises fixed-offset evolution in SFrame generation.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-5.s`
Companion test using `.cfi_adjust_cfa_offset` instead of redefining the CFA outright. It checks equivalent offset tracking through incremental updates.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-6.s`
Test for `.cfi_offset` after defining CFA offset. It validates saving a register at a fixed CFA-relative location in SFrame terms.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-7.s`
Variant of the previous case using `.cfi_rel_offset`. It checks relative-offset handling instead of explicit absolute CFA offset encoding.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-8.s`
Common SFrame skip test for `.cfi_val_offset` on non-interesting registers. The intent is to confirm these do not affect SFrame correctness.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-9.s`
Common SFrame skip test for a `.cfi_escape` sequence encoding expressions on a non-SP/FP/RA register. It verifies conservative-but-permissive handling of ignorable escapes.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-pr33810.s`
Regression for CFA-offset changes across a large `.ds.b` gap. It stresses location advancement bookkeeping inside SFrame generation.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-common-pr34026.s`
Deliberately incomplete procedure containing only `.cfi_startproc`. Purpose is graceful handling/diagnostics for malformed SFrame-related CFI streams.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-1.s`
s390x SFrame-positive case with saved GPRs, CFA offset changes, nontrivial frame register `r11`, and remember/restore-state usage. It validates realistic unwind-state evolution on s390x.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-2.s`
s390x variant of the prior test using `.cfi_rel_offset` instead of `.cfi_offset`. It checks equivalent frame modeling under relative save specifications.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-3.s`
Graceful-handling test with only `.cfi_def_cfa_register 11`. Visible source is intentionally odd to ensure SFrame does not crash on sparse input.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-err-3.s`
Negative s390x test setting `.cfi_return_column 7`, i.e. a non-default RA register. It checks that unsupported RA-column changes are rejected for SFrame.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-fpra-offset-1.s`
s390x test saving FP and RA at different stack offsets with `.cfi_rel_offset`, then restoring them in order. It isolates fixed CFA-relative FP/RA offset tracking.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-fpra-offset-2.s`
Same FP/RA offset test with reversed save ordering. It ensures SFrame logic depends on CFI meaning, not physical instruction order.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-fpra-register-1.s`
s390x test mapping RA and FP into floating-point registers via `.cfi_register`. It checks register-to-register tracking of important entities in SFrame.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-fpra-register-2.s`
Variant of the prior case with reversed assignment order. Again, the point is correctness of entity tracking independent of sequence.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-non-spfp-cfa-1.s`
s390x test choosing non-default frame register `r10` via `.cfi_def_cfa_register 10`. It checks whether SFrame tolerates CFA based on a nonstandard but explicit frame pointer.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-non-spfp-cfa-2.s`
Companion case using `.cfi_def_cfa 10, 320` directly instead of changing only the CFA register. Purpose is the same: non-default CFA base handling.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-pr33756.s`
Regression test mixing `.cfi_remember_state`, `.cfi_adjust_cfa_offset`, and `.cfi_restore_state` around save/restore motion. It targets prior SFrame state-machine bugs.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-ra-undefined-1.s`
s390x RA-undefined edge case using `.cfi_undefined 14`. It verifies that the return-address entity can become unavailable without crashing unwind generation.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-sp-register.s`
s390x test moving SP into floating register `f1` via `.cfi_register r15, f1`, then restoring it. Important because SFrame currently tracks SP specially and this stresses register remapping.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-1.s`
x86_64 SFrame-positive case with standard frame setup and many callee-saves, while non-interesting register offsets are intentionally present. It tests that SFrame keeps only relevant SP/FP/RA data and ignores the rest.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-2.s`
Graceful-handling x86_64 case with only `.cfi_def_cfa_register 6`. It is intentionally minimal and odd.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-3.s`
Test that `DW_CFA_GNU_args_size` encoded via `.cfi_escape` is safe to skip when the CFA is FP-based. It is about selective SFrame simplification.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-4.s`
Realistic x86_64 function with changing CFA register between `%rsp` and `%rbx`, remember/restore-state, stack realignment, vector spills, and indirect branches. It is a high-value integration specimen for nontrivial SFrame state transitions.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-5.s`
Test for FLEX FDE generation when `.cfi_register rip, 2` moves the tracked return address into `%rcx`. This is explicitly about RA-as-register modeling.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-6.s`
x86_64 test for RA transitioning from register-tracked (`.cfi_register rip, 3`) back to CFA+offset via `.cfi_offset rip, -8`. It targets flex-to-fixed state changes.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-7.s`
FLEX FDE test for changing RIP offset values over time (`-16` then `-8`). It checks offset divergence handling for the return-address entity.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-1.s`
x86_64 negative/warning case where `.cfi_escape` encodes a DWARF expression involving `%rsp`, a register of interest. The stated outcome is no SFrame FDE generation.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-2.s`
Similar skip/warning test, but with a `DW_CFA_val_offset` escape for `%rbp`. It confirms unsupported interesting-register escapes suppress SFrame output.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-3.s`
Another skip test packing multiple valid DWARF items into one `.cfi_escape`. The key point is that opaque multi-item escapes are treated conservatively and cause no SFrame FDE.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-4.s`
Test where `.cfi_undefined 7` makes `%rsp` undefined. Since SP is central for SFrame, this likely forces graceful no-output behavior.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-5.s`
Explicit no-output test for `.cfi_register rsp, rcx`. It documents that SFrame currently does not track SP via arbitrary register remapping.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-pr33277.s`
Regression that sets an enormous CFA offset beyond 4-byte representability. Purpose is graceful failure with no SFrame info for unrepresentable offsets.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-esc-expr-1.s`
Complex x86_64 function using `.cfi_escape` for both register and CFA expressions around stack realignment. It is a key parser/integration test for expression-based unwind states intermixed with ordinary CFI.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-esc-expr-2.s`
Smaller expression-based CFA test using a `DW_CFA_def_cfa_expression` escape. It isolates transition from expression-defined CFA back to plain `rsp` CFA.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-esc-expr-3.s`
Testcase where `%rbp` moves from DWARF-expression tracking to register tracking and then to CFA+offset. This exercises multi-stage tracked-entity representation changes.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-pr33170.s`
Regression-style x86_64 procedure in a cold section with repeated `.cfi_restore`/`.cfi_remember_state` patterns and ordinary code in between. It targets robustness on messy, compiler-like unwind streams.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-pr33756.s`
Regression for remember/restore-state around bare location advances and CFA adjustments. The visible source is small but probes SFrame state rollback correctness.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-ra-undefined-1.s`
x86_64 RA-undefined case using `.cfi_undefined 16` after a normal frame setup. It checks how SFrame handles an explicitly unavailable return address.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-ra-undefined-flex-1.s`
FLEX FDE case where RIP is first mapped to `%rbx` and later undefined. It exercises RA-as-register tracking followed by outermost-frame marking through undefined RA.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-signal-1.s`
Signal-frame test using `.cfi_signal_frame` plus an escape-based CFA expression tied to `%r9`. It checks that SFrame can at least parse this class of unusual unwind setup.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/common-empty-2.s`
Common no-output test where CFA register is not defined as SP/FP. It documents SFrame’s requirement that the CFA base be a recognized stack/frame pointer.

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/common-empty-3.s`
Common no-output test where the return column is changed from default. Its purpose is to confirm SFrame rejects unsupported RA-column customization.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-alpha-1.s`
Alpha function with traditional `.frame`, `.mask`, `.fmask`, and prologue directives from compiler output. It exercises GAS generation of unwind info from Alpha-specific frame metadata rather than explicit `.cfi_*`.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-alpha-2.s`
Tiny Alpha file with two `.ent` functions using `.frame` and `.prologue`. It is a lightweight multi-function smoke test for implicit CFI/unwind emission.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-alpha-3.s`
Explicit `.cfi_*` Alpha rewrite of a framed function, including saving GPRs/FPRs and switching CFA base to `$15`. It is the direct CFI-based counterpart to `cfi-alpha-1.s`.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-arc-1.s`
ARC CFI positive test with push-like stores, CFA offset adjustments, `.cfi_rel_offset`, and frame-pointer establishment. It validates explicit CFI on ARC prologue patterns.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-arm-1.s`
ARM CFI test for a classic APCS-style prologue plus explicit offsets for VFP registers (`s1`, `d11`). Main study point is that `.cfi_offset` accepts VFP register numbers, addressing PR 16694.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-1.s`
Common explicit-CFI test with `.cfi_def_cfa`, `.cfi_rel_offset`, and `.cfi_adjust_cfa_offset`. It is a small generic unwind-state evolution example.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-10.s`
Common negative test for an enormous CFA offset in `.eh_frame`. It exists to verify range checking and diagnostics for oversized offsets.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-2.s`
Generic CFI state-stack test using `.cfi_remember_state` and `.cfi_restore_state` around CFA-offset changes. It validates push/pop behavior of unwind state.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-3.s`
Minimal generic test for raw `.cfi_escape` bytes. Its role is acceptance and listing/object encoding of uninterpreted CFI opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-4.s`
Two back-to-back simple procedures each using remember/restore-state. It is a multi-procedure state-isolation smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-5.s`
Subsection-mixing test where one procedure’s CFI stream is interleaved with another subsection. It validates that GAS keeps unwind state tied to the correct section/subsection context.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-6.s`
Generic personality/LSDA test covering repeated and changed `.cfi_personality` and `.cfi_lsda` directives. It is object-format relevant because these directives drive EH frame augmentation data.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-7.s`
Range/advancement test with large `.skip` gaps and changing CFA rules. It stresses address-delta encoding in CFI rows.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-8.s`
Common explicit-CFI test for `.cfi_val_offset` directives. It distinguishes value-location semantics from ordinary saved-register offsets.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-common-9.s`
Section-switching test that starts in `.eh_frame` and flips to `.debug_frame` midstream. It checks how GAS handles CFI section selection consistency.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-diag-1.s`
Tiny diagnostic test using `.cfi_offset 0, 1`, presumably an invalid offset/register combination. Purpose is clear error reporting, not code generation.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-hppa-1.s`
HPPA CFI test using `.PROC`, `.CALLINFO`, `.ENTRY`, and explicit `.cfi_*` around frame setup and calls. It integrates HPPA ABI prologue conventions with generic unwind directives.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-i386-2.s`
Short i386 CFI example with `push %ebp`, `push %ebx`, alignment, and matching offsets/CFA changes. It is a compact regression for offset tracking across pushes.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-i386.s`
Larger i386 generic CFI showcase with multiple functions: local-stack allocation, standard frame-pointer prologue, alternative CFA register in `%ebx`, `_start`, and exhaustive register-number `.cfi_undefined` coverage. It is both tutorial-like and parser-range coverage for x86 register namespaces.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-label.s`
CFI label test using `.cfi_label` to mark points within an unwind stream and pair them with `.cfi_escape`. Its role is symbol emission and association inside CFI data rather than normal code flow.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-m68k.s`
m68k generic CFI example covering stack allocation, `link/unlk` frame management, and standard function nesting. It mirrors the i386/x86_64 pedagogical pattern for the m68k ABI.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-mips-1.s`
MIPS explicit-CFI test with `.frame`, `.mask`, stack adjustment, and CFA switch to `$fp`. It validates interaction of classic MIPS frame directives with manual `.cfi_*`.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-ppc-1.s`
PowerPC CFI example with `stwu` frame allocation, LR save/restore, multiple callee-saves, and explicit offsets. It checks mapping of PPC GPR/LR conventions into CFI rows.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-s390-1.s`
31-bit s390 CFI example with `stm`, PC-relative constant loads, frame allocation, and call sequences. It validates offset accounting and saved-register coverage on the 31-bit ABI.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-s390x-1.s`
64-bit s390x counterpart with `stmg`, `aghi`, and `brasl` calls. Main study point is the larger save area and 64-bit register handling in explicit CFI.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-sh-1.s`
SuperH CFI example tracking pushes of `r14` and `pr`, changing CFA register to `r14`, then allocating locals. It is a good small specimen of non-x86 frame establishment.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-sparc-1.s`
SPARC 32-bit CFI test around `save`, `.cfi_window_save`, and `%o7` to `%i7` return-address register mapping. It focuses on register windows and their unwind representation.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-sparc-2.s`
SPARC test combining a `%r_disp8` relocation, `.cfi_escape`, and `.cfi_label`. It exercises CFI-label-relative encodings and escape byte layout.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-sparc64-1.s`
SPARC64 counterpart to the 32-bit SPARC example, with `save`, window-save CFI, and calls. It ensures unwind handling across the 64-bit register-window ABI.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-x86_64-2.s`
Negative x86_64 CFI test with `.cfi_def_cfa_offset -32`. Purpose is simple diagnostics for invalid CFA offsets.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cfi-x86_64.s`
Large x86_64 generic CFI showcase covering stack-allocation-only functions, classic `%rbp` frame setup, alternative CFA register `%r8`, `_start`, all major `.cfi_*` directives, and exhaustive register-number `.cfi_undefined` coverage. It is both parser coverage and a cross-check of the x86_64 unwind register namespace.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/cie-version.s`
Minimal CFI smoke test likely used with harness options that vary CIE version expectations. Visible source only ensures a basic unwind record exists.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/listing.s`
Listing-oriented CFI test with many `.cfi_escape` forms, `.cfi_label`, ULEB/SLEB helpers, and two functions. It is aimed at assembler listing/output formatting and raw escape emission accuracy.

## `sources/binutils-gdb/gas/testsuite/gas/cfi/reloc-pe-i386.s`
PE/i386-specific CFI section test forcing `.debug_frame`. It checks relocation behavior for CFI data under PE/COFF output.

## `sources/binutils-gdb/gas/testsuite/gas/coff/func1.s`
COFF symbol-table test using macro `fcn` to emit `.def/.scl/.type` records for static functions, plus one global `test`. It focuses on function symbol classification in COFF rather than instructions.

## `sources/binutils-gdb/gas/testsuite/gas/coff/func2.s`
COFF extension of `func1.s` adding `efcn` macro to emit `.efcn` end markers with `.val .`. It validates paired function-start/function-end symbol records.

## `sources/binutils-gdb/gas/testsuite/gas/coff/func3.s`
Variant COFF test where one function (`inner`) lacks an explicit `efcn` while others have it. The point is symbol-table behavior for mixed presence of end markers.

## `sources/binutils-gdb/gas/testsuite/gas/coff/func4.s`
COFF function-record test interleaving `.text` and `.data` between function definitions and `efcn` records. It checks that symbol boundaries survive section switches.

## `sources/binutils-gdb/gas/testsuite/gas/coff/tag.s`
COFF type/tag metadata test modeling an enum and tagged object definitions via `.def`, `.tag`, `.size`, and `.type`. It is object-format-heavy and useful for debugging symbol/type emission.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/add_test.s`
CR16 positive opcode matrix for `add*` families across byte/word/dword widths, carry variants, immediates, register pairs, and stack pointer forms. It is straightforward parser/encoder coverage with many immediate-size boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/and_test.s`
CR16 positive matrix for `andb/andw/andd` using immediate, register, and register-pair forms. It focuses on width-dependent encoding and immediate-size acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/ash_test.s`
CR16 arithmetic-shift coverage for byte/word/dword widths with signed immediate counts and register-controlled counts. Key study point is that negative immediates encode right shifts.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/bal_test.s`
CR16 `bal` branch-and-link coverage over several register-pair and displacement sizes. It validates long PC-relative call encoding and register-pair destination syntax.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/bcc_test.s`
CR16 conditional-branch matrix for 9/17/25-bit displacements and many condition codes. It is mainly about branch-range encoding thresholds.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/beq0_test.s`
Targeted CR16 `beq0b/beq0w` test using small positive displacements. It isolates zero-compare short-branch forms.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/cbitb_test.s`
CR16 byte bit-clear test across absolute, relative, indexed, base+disp, and pair-base addressing forms. It is a heavy addressing-mode matrix rather than an opcode-family expansion.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/cbitw_test.s`
Word-width companion to `cbitb_test.s`, with additional larger bit indices appropriate to word operations. It stresses the same addressing grammar at a wider data size.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/cinv_test.s`
Tiny CR16 cache/control-style test for `cinv` variants with bracketed option lists like `[i,u]` and `[d,i,u]`. It is mainly parser coverage for this unusual option syntax.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/cmp_test.s`
CR16 compare matrix over byte/word/dword widths with immediate, register, register-pair, and stack-pointer cases. It validates operand-size encoding and signed immediate boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/excp_test.s`
Small CR16 exception mnemonic coverage for symbolic exception names like `svc`, `dvz`, `bpt`, and `dbg`. Purpose is alias/parser acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/jal_test.s`
CR16 `jal` coverage with register-pair source and destination combinations. It isolates the register-pair call form from `bal`’s PC-relative cases.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/jcc_test.s`
CR16 conditional jump matrix to register-pair targets, including `jump` and `jusr`. It exercises indirect conditional-control-flow syntax.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/loadb_test.s`
Large CR16 byte-load addressing-mode matrix: absolute, reloc-relative `[r12]/[r13]`, base+disp, pair-base, and relative indexed forms. Main value is exhaustive coverage of the backend’s address-expression grammar.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/loadd_test.s`
CR16 doubleword-load counterpart to `loadb_test.s`, using register-pair destinations throughout. It targets pair-register encoding across the same address families.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/loadm_test.s`
Short CR16 matrix for `loadm` and `loadmp` counts `1..8`. It isolates block-load count encoding.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/loadw_test.s`
CR16 word-load addressing matrix, structurally matching `loadb_test.s` but with word width. It helps separate width-specific encoding from address parsing.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/lpsp_test.s`
CR16 privileged-register move coverage for `lpr/lprd` and `spr/sprd` across processor registers like `psr`, `cfg`, `intbase`, `isp`, `usp`, `dsr`, `dcr`, `car0`, and `car1`. This is ABI/tooling-relevant because these names map to special register encodings.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/lsh_test.s`
CR16 logical-shift matrix for byte/word/dword widths with immediate and register counts. Like `ash_test.s`, negative immediates denote one shift direction, so boundary counts are important.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/mov_test.s`
CR16 move-family coverage for `mov*`, `movx*`, and `movz*` across widths and register-pair destinations. It checks sign/zero-extension variants in addition to ordinary moves.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/mul_test.s`
CR16 multiply and MAC matrix: `mul*`, signed-extend variants `muls*`, and `mac[q/u/s]w`. It covers width/pair interactions and specialized accumulator-like forms.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/or_test.s`
CR16 `or*` opcode matrix over byte/word/dword widths, immediates, and register pairs. It is pure positive encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/pic1.s`
CR16 PIC relocation test using `@c`, `@l`, and `@cpic` against data and code symbols. It is object-format/relocation-focused, not instruction-diverse.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/pic2.s`
Second CR16 PIC test using GOT-style relocations `@GOT` and `@cGOT` with `loadd`. It checks alternate relocation classes for position-independent references.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/pop_test.s`
CR16 positive matrix for `pop` with count/register/`RA` combinations. It validates compact stack-pop encoding forms.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/popret_test.s`
CR16 `popret` matrix mirroring `pop_test.s` but including implicit return behavior. It targets the specialized combined epilogue opcode forms.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/push_test.s`
CR16 `push` coverage for count/register/`RA` combinations plus direct `push ra`. It focuses on accepted compact prologue encodings and some commented-out invalid cases.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/sbitb_test.s`
CR16 byte bit-set matrix matching the structure of `cbitb_test.s`. Main interest is exhaustive addressing coverage for the set-bit variant.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/sbitw_test.s`
Word-width bit-set matrix, structurally parallel to `cbitw_test.s`. It verifies larger bit-index handling and the same rich address families.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/scc_test.s`
CR16 set-on-condition matrix using register destinations for many condition codes. It isolates the scalar condition-result instruction family.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/storb_test.s`
Huge CR16 byte-store matrix covering register stores and immediate stores across absolute, relative, base+disp, pair-base, and indexed addressing. It is a key backend test because store grammar is more varied than simple arithmetic forms.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/stord_test.s`
CR16 doubleword-store counterpart to `storb_test.s`, using register-pair sources and the same address families. It focuses on pair encoding plus addressing complexity.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/storm_test.s`
Short CR16 block-store matrix for `storm` and `stormp` counts `1..8`. It isolates count encoding for multi-register store instructions.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/storw_test.s`
CR16 word-store matrix combining register stores and immediate stores across the full address grammar. Like `storb_test.s`, it is especially useful for displacement-size and relocation-form coverage.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/sub_test.s`
CR16 subtract-family matrix over `sub*`, carry-borrow variants, widths, immediates, and register pairs. It is basic positive encoder coverage with size-boundary emphasis.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/tbit_test.s`
CR16 register-only bit-test matrix for immediate and register-specified bit numbers. It checks legal register range and condition-setting opcode parsing.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/tbitb_test.s`
CR16 byte memory bit-test matrix paralleling the `cbitb`/`sbitb` files. It is another exhaustive address-form validation case.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/tbitw_test.s`
Word-width memory bit-test matrix, mirroring `tbitb_test.s` with higher legal bit numbers. Same integration role: address grammar and operand-range coverage.

## `sources/binutils-gdb/gas/testsuite/gas/cr16/xor_test.s`
CR16 `xor*` positive matrix over byte/word/dword widths and register-pair forms. It is straightforward width/operand encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/cris/abs32-1.s`
CRIS absolute-32 relocation/control-flow test using local/global/external symbols with `jump`, `jsr`, and `jsrc`, including filler `.dword`s after `jsrc`. It is relocation-heavy and useful for verifying absolute call/jump fixups.

## `sources/binutils-gdb/gas/testsuite/gas/cris/addi.s`
CRIS positive test for `addi` in byte/word/dword widths across several register combinations under `.syntax no_register_prefix`. It is a compact parser/encoder smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/cris/arch-err-1.s`
Negative CRIS directive test with an invalid `.arch something`. It ensures directive-operand validation.

## `sources/binutils-gdb/gas/testsuite/gas/cris/arch-err-2.s`
Negative CRIS test for mismatch between command-line `--march=v0_v10` and source `.arch v32`. It checks consistency diagnostics between file directives and assembler configuration.

## `sources/binutils-gdb/gas/testsuite/gas/cris/arch-err-3.s`
Another CRIS march-mismatch case, this time from `--march=common_v10_v32` to `.arch v32`. It covers a different command-line/source compatibility path.

## `sources/binutils-gdb/gas/testsuite/gas/cris/arch-err-4.s`
CRIS mismatch test from `--march=v10` to `.arch common_v10_v32`. The point is the same: correct directive-vs-option rejection.

## `sources/binutils-gdb/gas/testsuite/gas/cris/arch-err-5.s`
CRIS mismatch test from `--march=v10` to `.arch v0_v10`. It closes out the directive compatibility matrix.

## `sources/binutils-gdb/gas/testsuite/gas/cris/binop-segref.s`
CRIS regression for symbol-difference expressions across `.text` and `.data` segments, using many `add.{b,w,d}` forms against forward/backward label deltas of varying magnitude. It is particularly ABI/tooling-relevant because it tests operand-size inference and relocation/value folding for section-relative arithmetic.
