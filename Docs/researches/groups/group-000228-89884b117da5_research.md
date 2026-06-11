## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/brlenbug.s`
Large HPPA regression input centered on `regex_compile`, plus exported data `re_syntax_options`, `re_error_msg`, `re_max_failures`, and a 256-byte `re_syntax_table`. Visible dependencies are heavy: `malloc/realloc/free/memset/strcmp`, ctype tables, and helper routines like `store_op1`, `insert_op2`, `compile_range`, and `group_in_compile_stack`; integration-wise this stresses GAS on real compiler output with PIC relocations, dense local labels, computed switch branches, and repeated fragment growth. Main risks are layout sensitivity, branch/fragment-length handling, and the fact this is only a partial view of a much larger compiled routine; study it by tracking the prologue, the realloc/error-exit pattern ending at `L$0867`, and the character-class parsing block around `L$C0016`..`L$C0027`.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/common.s`
Minimal HPPA symbol-definition test covering `.code`, `.data`, `.long`, and `.comm` with `text_symbol`, `data_symbol`, and `common_symbol`. It depends only on `external_symbol` being unresolved/external and exercises relocation emission plus common-symbol handling; the main risk is assembler/linker disagreement on section placement or `.comm` semantics.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/fragbug.s`
Single-instruction HPPA input: `.code` plus `nop`. Its role is likely to reproduce a fragment-management corner case with the smallest possible code section; there are no dependencies, and the only real study point is that even trivial inputs can expose frag bookkeeping bugs.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/globalbug.s`
HPPA section/subspace setup that explicitly exports `$global$`, then computes the address of `ivaaddr` using `L%...-$global$` and `R%...-$global$` relocations inside a `.proc`. Important symbols are `$global$` and `ivaaddr`; integration-wise this is testing how GAS handles HPPA space/subspace directives plus DP-relative relocation syntax. Risk is high sensitivity to HPPA-specific section metadata and relocation pairing.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/importbug.s`
HPPA procedure test with exported data symbol `foo`, imported code symbol `__main`, and an in-function lowercase `.import foo` directive. It exercises mixed-case directive parsing, symbol attribute propagation, and standard HPPA proc/callinfo prologue/epilogue generation; the main risk is case-sensitivity or late import handling differing from `.IMPORT`.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/labeldiffs.s`
Tests label-difference expressions by exporting `icode` and `szicode`, then emitting `.word ic_argv1-icode`, `.word ic_path-icode`, and `.word szicode-icode` around large `.blockz` buffers. The integration role is relocation/arithmetic correctness for symbol differences within one assembly unit; risk is that width/truncation or section-base rules could silently produce bad constants. Study note: the comments describe the intended pointer-table layout, so the `.word` values are the real point of the file.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/locallabel.s`
Very small parser test defining `Label:` followed by HPPA-style local label `L$01234:`. No code is emitted beyond label declarations; the value is in confirming that this local-label spelling is accepted and distinguished from ordinary symbols.

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/ss_align.s`
HPPA section/subspace attribute test using `.SPACE`/`.SUBSPA` with `QUAD`, `ALIGN`, `ACCESS`, and `CODE_ONLY`, then defining `sym1`. The visible purpose is object-layout metadata emission rather than instruction encoding; risk is exact attribute encoding and alignment semantics being target-specific and easy to regress.

## `sources/binutils-gdb/gas/testsuite/gas/i386/287.s`
16-bit x86 feature-gating test: `.code16`, `.arch i286`, `.arch .287`, then `fnsetpm`, `frstpm`, and `fsetpm`. It has no symbol dependencies beyond `_8087`; its role is to verify 287-only instruction acceptance under the right arch directives.

## `sources/binutils-gdb/gas/testsuite/gas/i386/387.s`
Simple x87 extension test for 387+ instructions: `fcos`, `fprem1`, `fsin`, `fsincos`, `fucom`, `fucomp`, `fucompp`. Integration role is instruction-table coverage for post-8087/287 mnemonics; risk is mainly alias/availability gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/8087.s`
16-bit `.arch i8086` plus `.arch .8087` input covering `fdisi`, `feni`, `fndisi`, and `fneni`. It specifically exercises 8087-only acceptance and likely rejection elsewhere; the study point is old-FPU arch gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/absrel.s`
Broad relocation-expression matrix defining absolute symbols (`abs`, `abs2`), local/global text symbols (`loc`, `glob`, `loc2`, `glob2`), extern/weak/common/data symbols, then using many `mov symbol-or-difference,%eax` forms. Its role is to validate absolute vs relocatable expression folding, `.org` effects, symbol assignment, and data/text cross-section references; risk is silent misclassification of expressions into absolute or relocatable forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/addend.s`
Tiny GOT-relocation addend test in both AT&T and Intel syntax: `foo@GOT` and `foo@GOT + 4`. The important symbol is unresolved `foo`; this checks parser/reloc handling of addends attached to GOT references, which is easy to regress when syntax frontends differ.

## `sources/binutils-gdb/gas/testsuite/gas/i386/addr16.s`
Address-size override coverage for absolute memory operands in default 32-bit text using `addr16 mov ...`. It exercises all `al/ax/eax` load/store combinations and verifies the emitted address-size prefix rather than instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/addr32.s`
Complement of `addr16.s`: runs in `.code16` and forces 32-bit addressing with `addr32`, including large displacements, immediates, and stack references. Integration role is prefix generation and operand-size/address-size interaction; risk is encoder confusion around 16-bit mode plus 32-bit addresses.

## `sources/binutils-gdb/gas/testsuite/gas/i386/adx.s`
ADX coverage for `adcx`/`adox`, their `l` suffixed aliases, multiple memory forms, both syntaxes, and a repeated `.code16` Intel block. Dependencies are only arch support implied by the mnemonics; the main risk is operand-order and mode-specific encoding drift between AT&T and Intel parsers.

## `sources/binutils-gdb/gas/testsuite/gas/i386/aes.s`
AES instruction coverage in AT&T and Intel syntax: `aesenc/aesenclast/aesdec/aesdeclast/aesimc/aeskeygenassist`. Its role is straightforward encoder/parsing coverage, with the immediate-bearing `aeskeygenassist` being the most syntax-sensitive case.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-1.s`
Alignment-fill test using `.balign 8, 0x90` between ordinary instructions. This is about emitted padding bytes, not control flow; the main risk is wrong fill value or skipped alignment.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-1.s`
Dense control-flow layout test with `je` and `jmp` around lots of filler instructions and a fallthrough label `.L_2/.L_3`. It is clearly designed to stress branch-alignment heuristics and relaxation near conditional branches; risk is extreme sensitivity to exact instruction sizes and any change in alignment policy.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-2.s`
Similar alignment stress case, but focused on indirect `jmp *%eax`, indirect `call *%eax`, direct `call foo`, and memory-indirect `call *foo`. Integration role is making sure branch/call alignment logic treats different transfer types correctly.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-3.s`
Branch-alignment test built around `call ___tls_get_addr` and `call *___tls_get_addr@GOT(%ecx)`. Important dependency is the GOT-form symbol reference; the visible risk is special handling of PLT/TLS-related calls changing padding or relaxation behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-4.s`
Alignment case for terminal control-flow instructions `ret` and `ret $30`, with dead code following each. It checks whether return instructions interact cleanly with branch-alignment padding and section layout.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-5.s`
Loop-oriented alignment test using `.p2align 4,,15`, backward `jne`, `rep stosl`, and `call bar`. The third alignment argument caps skipped bytes, so the file is really about thresholded loop/header alignment behavior; risk is policy drift in max-skip handling.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-6.s`
Very small but tricky input: `.nops 62`, raw `.byte 0xf2`, then `jnc .L0`. It looks aimed at prefix-byte adjacency and branch-boundary calculations; study note is that the naked `0xf2` matters more than the branch itself.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-7.s`
Backedge alignment test using `pcmpestrm` followed by `jo .L1`. The special instruction is long and SSE4.2-specific, so this file likely checks branch placement after atypical instruction encodings.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-8.s`
Same pattern as `align-branch-7.s`, but with VEX-encoded `vpcmpestrm`. It extends the alignment test to AVX-length encodings, where instruction-size changes are the main risk.

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-9.s`
A richer branch-alignment stress file with `jo`, `je`, `jc`, `jl`, plain labels `label2/label3`, and many filler moves. It broadens condition-code and label-name coverage; risk remains exact layout dependence.

## `sources/binutils-gdb/gas/testsuite/gas/i386/amd.s`
AMD/3DNow! coverage including `prefetchw`, `femms`, many `pf*` instructions, `syscall/sysret`, `rdtscp`, and one raw `.insn` encoding. This file is valuable because it mixes legacy AMD SIMD, system instructions, and manual opcode construction; the risk surface is operand parsing and nonstandard encoding paths.

## `sources/binutils-gdb/gas/testsuite/gas/i386/amdfam10.s`
Tests AMD Family 10-era instructions in both syntaxes: `lzcnt`, `popcnt`, `extrq`, `insertq`, `movntsd`, and `movntss`, ending with `.p2align 4,0`. Integration role is feature gating plus Intel/AT&T parity; the immediate forms of `extrq/insertq` are the main syntax hotspot.

## `sources/binutils-gdb/gas/testsuite/gas/i386/amx-complex-inval.s`
Negative test containing only `tcmmimfp16ps` and `tcmmrlfp16ps`. Its purpose is rejection coverage for illegal AMX-COMPLEX forms; if GAS accepts this file, the test failed.

## `sources/binutils-gdb/gas/testsuite/gas/i386/apx-nci-ndd-nf.s`
Parameterized APX test using `.irp feat, f, nci, ndd, nf, nci_ndd_nf`, resetting to `generic64` and enabling prerequisite features before `.arch .apx_\feat`. It exercises new APX register/operand forms, `{nf}`/`{load}`/`{store}`/`{evex}` decorators, and the disable path `.noapx_nci_ndd_nf`; risk is feature-composition bugs rather than single-instruction encoding.

## `sources/binutils-gdb/gas/testsuite/gas/i386/apx-push2pop2-inval.s`
Negative APX test in a 32-bit-context file using 64-bit registers with `push2/push2p/pop2/pop2p`. The role is explicit rejection coverage for width/mode mismatch.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-1.s`
`.arch generic32` plus `.arch .sse4.1` smoke test for `ptest`, `round*`, and `phminposuw`. This validates that SSE4.1 enables the expected instruction subset.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-10-1.s`
Visible content is only `.include "arch-10.s"`. This wrapper’s role is to rerun the shared `arch-10.s` feature matrix under a separate harness/configuration; no extra symbols or behavior are defined here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-10-2.s`
Only includes `arch-10.s`. Study note: all real instruction coverage lives in the included file, so this file’s importance is as a configuration alias, not a standalone source.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-10-3.s`
Only includes `arch-10.s`. The dependency on an unseen shared file is the entire integration story here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-10-4.s`
Only includes `arch-10.s`. Risk is harness-side differences, not source complexity.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-10-5.s`
Contains only `.text`. As visible source it is an empty control/placeholder input with no symbols or instructions; any stronger semantics would come from external test harness logic not shown here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-10-6.s`
Only includes `arch-10.s`. Like the other wrappers, it exists to reuse the shared feature matrix under another external setup.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-10.s`
Shared `-march=` feature matrix covering many ISA families from `cmove`/`clflush`/`syscall` through AVX, AES, PCLMUL, FMA, MOVBE, EPT, RDTSCP, PadLock, BMI/TBM, and `monitor`. Its integration role is to map arch-option handling against a broad cross-feature sample; the risk is that one file exercises many independent gate tables, so failures can be broad but nonlocal.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-11.s`
Tests additive `.arch` behavior by enabling `.sse` then `.mmx`, followed by `divss` and `pminub`. It is more about feature-stack semantics than those specific instructions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-12.s`
Uses `.arch .3dnowa` then emits `pswapd` and `pminub`. The key question here is what features `.3dnowa` implies transitively; risk is incorrect implication tables.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-13.s`
Newer feature matrix including SMAP, ADX, RDSEED, CLZERO, XSAVEC/XSAVES, CLFLUSHOPT, MONITORX/MWAITX, CLWB, MCOMMIT, RDPID, RDPRU, VMGEXIT, and WBNOINVD. Integration role is arch-gating breadth; the alternate `repne; vmmcall` encoding for `vmgexit` is a notable binary-tooling edge case.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-14-1.s`
AVX-512 and related feature matrix with `zmm`/masking forms across AVX512F/DQ/IFMA/CD/BW/VL/BF16/VBMI/VBMI2/VNNI/BITALG/VPOPCNTDQ plus `gf2p8mulb`. It is a compact acceptance test for many separate feature bits, so the risk is feature-subset misclassification.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-14.s`
Short feature probe for `invlpgb`, `tlbsync`, `pvalidate`, `rdpkru`, and `wrpkru`. The file targets arch-option coverage for newer system/security instructions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-15.s`
Small modern-feature file with `{vex} vpdpbusd`, `movdiri`, `movdir64b`, and `vp2intersectd`. Its importance is mixed feature gating and explicit encoding-prefix selection.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-16.s`
Covers `vbmacor16x16x16`, `vbcstnebf162ps`, `vpmadd52huq`, `vpdpbssd`, and `vaddph`. This is effectively a compact “new ISA families” matrix spanning BMM, NE-CONVERT, IFMA, VNNI-INT8, and FP16.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-2.s`
`.arch .sse4.2` acceptance test for `ptest`, `round*`, and `crc32`. The contrast with `arch-1.s` is the addition of the SSE4.2-only CRC instruction.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-3.s`
Uses `.arch .sse4` rather than a numbered subset, then emits both SSE4.1-style and SSE4.2-style mnemonics. The study point is whether GAS treats `.sse4` as a combined umbrella feature.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-4.s`
Exception/undefined-instruction parser test covering `ud0`, `ud1`, `ud2`, `ud2a`, and `ud2b` with operand variants. It is about mnemonic aliases and encoding selection, not runtime behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-5.s`
Minimal `.arch .sse4.2` file with `popcnt` and `crc32`. It isolates feature-table behavior for those two mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-6.s`
Minimal `.arch .sse4` file with `popcnt` and `crc32`. Its value is in how `.sse4` is interpreted relative to `.sse4.2`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-7.s`
`.arch .abm` test for `popcnt` and `lzcnt`. The visible issue under test is whether ABM implies both instructions for GAS feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-9.s`
Single-instruction `.arch .padlock` test using `xstorerng`. It is a narrow gate check for VIA PadLock support.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1-1.s`
Only includes `arch-avx-1.s`. This is a wrapper around the shared AVX/AES/PCLMUL/GFNI test body.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1-2.s`
Only includes `arch-avx-1.s`. No standalone symbols or config beyond the include.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1-3.s`
Only includes `arch-avx-1.s`. Integration role is external-harness reuse.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1-4.s`
Only includes `arch-avx-1.s`. Any behavioral differences come from how the harness assembles it, not from the source itself.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1-5.s`
Only includes `arch-avx-1.s`. The shared dependency is the whole test payload.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1-6.s`
Only includes `arch-avx-1.s`. This is another source-level alias for the same included matrix.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1-7.s`
Only includes `arch-avx-1.s`. Nothing visible here beyond include indirection.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1-8.s`
Only includes `arch-avx-1.s`. Study note: all substantive notes belong to the shared include.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-avx-1.s`
Compact shared AVX feature test for `vaesenc`, `vpclmulqdq`, and `vgf2p8mulb`. It checks that AVX-encoded forms of AES/PCLMUL/GFNI instructions are accepted together.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-dflt.s`
Tests `.arch default` reset semantics by alternating `default` and `generic32` around several `cmov*` instructions. Important configuration symbols are the directives themselves; the risk is state not resetting cleanly across directive changes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-stk.s`
Exercises `.arch push`/`.arch pop` stack behavior, mixed with `.code16`, `.code32`, and `.code16gcc`. It is explicitly about state stacking and restoration rather than the `cmov*` instructions themselves; the notable risk is arch-stack imbalance/edge-case handling.

## `sources/binutils-gdb/gas/testsuite/gas/i386/att-regs.s`
Parser stress test for `.att_syntax noprefix`, arch changes, and register-name lexing across 16/32/64-bit modes, including `st`, control/debug/test regs, MMX/XMM/YMM, and a label named `ymm8:`. Its integration role is ensuring tokens are interpreted correctly as registers or symbols depending on context; the main risk is ambiguity in noprefix AT&T syntax.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-16bit.s`
Wrapper that sets `.code16`, includes unseen `avx.s`, then adds one explicit `vaddps (%bx),%ymm6,%ymm2` after restoring `.att_syntax prefix`. Visible purpose is AVX parsing/encoding in 16-bit mode; because `avx.s` is not shown, only the wrapper behavior and the extra BX-addressing case can be analyzed here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-gather.s`
Large gather-encoding matrix covering `vgather*` and `vpgather*` forms, both syntaxes, different vector widths, XMM/YMM index registers, scales, and carefully chosen displacement boundaries. Integration role is encoder correctness for complex addressing and register-class rules; risk is high because gather syntax is one of the most operand-sensitive AVX areas.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-ifma-inval.s`
Negative AVX-IFMA test with `.arch .noavx512ifma`, then masked XMM and ZMM forms of `vpmadd52huq`. The point is rejection under disabled feature flags and illegal width/masking combinations.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-ifma.s`
Macro-driven AVX-IFMA coverage for `vpmadd52huq` and `vpmadd52luq` across EVEX/VEX, XMM/YMM, register/memory operands, then explicit arch-state toggles (`.noavx512vl`, `.noavx512ifma`, `.noavx512f`, `.avx_ifma`). This file’s role is to separate base AVX512IFMA behavior from the narrower `avx_ifma` subset; risk is feature-interaction regressions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-ne-convert.s`
Extensive AVX-NE-CONVERT matrix covering broadcast/convert mnemonics, XMM/YMM widths, register and memory forms, EVEX/VEX/VEX3 spellings, both syntaxes, and boundary displacements like `254`, `2032`, `4064`, `-2048`, `-4096`. It is strongly encoding-focused: the immediate study value is how displacement-size cutoffs and alternate prefix spellings are exercised.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-scalar-2.s`
Short scalar-move test for `movd/movq` versus `vmovd/vmovq`, under comments indicating `-mavxscalar=256 -msse2avx`. It checks when GAS should emit legacy vs VEX forms and how register/memory forms behave under those options.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-scalar.s`
Very broad scalar AVX coverage for single- and double-precision VEX forms, compare pseudo-mnemonics, conversions, memory addressing variants, and both AT&T/Intel syntaxes. Important symbols are mostly the instruction families themselves; integration-wise this is a parser/encoder torture test for scalar AVX aliases and operand-order rules. Main risks are alias normalization, memory operand printing/parsing symmetry, and accidental divergence between syntax frontends.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-vex.s`
Parameterized test over several `.arch` states (`default`, `.noavx512vl`, `.noavx512f`, `.avx_vnni`, `.avx_ifma`, `.avx_ne_convert`) that still emits VEX-capable forms like `vpdpbusd`, `vpmadd52luq`, and `vcvtneps2bf16*`. Its role is specifically to verify VEX availability/selection under different feature masks; risk is subtle cross-feature leakage.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-vnni-int16.s`
Large encoding matrix for AVX-VNNI-INT16 instructions (`vpdpwsud`, `vpdpwsuds`, `vpdpwusd`, `vpdpwusds`, `vpdpwuud`, `vpdpwuuds`) across XMM/YMM, both syntaxes, and displacement boundaries. Like the other AVX matrix files, it is about exact encoding legality more than instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-vnni-int8.s`
Parallel matrix for AVX-VNNI-INT8 instructions (`vpdpbssd`, `vpdpbssds`, `vpdpbsud`, `vpdpbsuds`, `vpdpbuud`, `vpdpbuuds`) with the same width/syntax/displacement coverage strategy. Study note: the repeated boundary values show this file is also checking disp8/disp32 compression behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-vnni-inval.s`
Negative test with `.arch .noavx512_vnni`, then masked XMM and ZMM `vpdpbusd` forms. Its job is to ensure disabled-feature and illegal-form rejection remains intact.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-vnni.s`
Macro-based AVX-VNNI test for `vpdpbusd`, `vpdpwssd`, `vpdpbusds`, and `vpdpwssds`, across EVEX/VEX/VEX3 and memory operands, followed by explicit `.noavx512vl`, `.noavx512_vnni`, `.noavx512f`, and `.avx_vnni` state changes. It validates both feature gating and allowed VEX3 encodings.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-wig.s`
Massive instruction corpus for WIG and related AVX/VEX encodings, spanning BMI/LWP/KMASK forms and a very large SSE/AVX vector instruction set with occasional `{store}` decorators. Its integration role is broad binary-tooling coverage: parser, prefix choice, alias handling, operand typing, and VEXization across many mnemonic families. The main risk is sheer surface area: a single backend change can break many unrelated cases, so this file is best studied as a coverage inventory rather than a coherent algorithm.
