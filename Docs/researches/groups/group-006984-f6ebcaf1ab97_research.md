## `sources/llvm-project/llvm/test/MC/X86/intel-syntax.s`
Purpose: broad Intel-syntax parser/canonicalization coverage for `llvm-mc`, including address-expression folding, symbol arithmetic, size keywords, alias mnemonics, FPU stack forms, string ops, segment overrides, EVEX/AVX forms, and expected warnings on size-only string operands. Important symbols/config: `.set number, 8`, labels like `_foo/_test/_nop_label`, `CHECK` plus `CHECK-STDERR`, and `-x86-asm-syntax=intel --output-asm-variant=0`; dependencies are `llvm-mc` and `FileCheck`. Integration role: this is the high-entropy regression net for Intel parser behavior and AT&T pretty-print normalization; main risks are precedence bugs in bracket expressions, wrong size inference, alias drift (`setc/setnae`, `cmov*`, `ret/lret`, FPU ops), and diagnostic text changes for string instructions.

## `sources/llvm-project/llvm/test/MC/X86/invalid_opcode.s`
Purpose: verifies that raw opcode bytes `.word 0xffff` survive object emission/disassembly and are printed as `<unknown>`. Important config is the `llvm-mc -filetype=obj | llvm-objdump -d` pipeline on `x86_64`. Integration role: a minimal disassembler fallback test; risk is accidental decoding of invalid encodings or changed `<unknown>` formatting.

## `sources/llvm-project/llvm/test/MC/X86/large-bss.s`
Purpose: checks that an enormous `.bss` `.zero 0x10000000000000` becomes an ELF `SHT_NOBITS` section with the exact 64-bit size. Important config is `llvm-readobj -S` on an `x86_64-pc-linux` object. Integration role: validates large section-size plumbing in MC/ELF writers; risk is overflow/truncation in section headers or conversion to a data-backed section.

## `sources/llvm-project/llvm/test/MC/X86/line-table-sections.s`
Purpose: regression for `.loc` state leaking across section boundaries and creating bogus line-table relocations. Important symbols/config: `.file 1 "fail.cpp"`, trailing `.loc`, then switch to `.other_section`; `CHECK-NOT: RELOCATION RECORDS`. Integration role: ties debug-line emission to section bookkeeping; risk is stale debug-location state causing relocation pollution in later sections.

## `sources/llvm-project/llvm/test/MC/X86/lit.local.cfg`
Purpose: per-directory test gating so X86 MC tests are skipped when the build lacks X86 support. Important symbol is `config.root.targets`; it sets `config.unsupported = True` if `"X86"` is absent. Integration role: keeps the suite target-aware; risk is silent false failures on non-X86 builds.

## `sources/llvm-project/llvm/test/MC/X86/lkgs-att.s`
Purpose: encoding coverage for the `lkgs` instruction in AT&T syntax, including register and varied memory forms, plus rejection on `i386`. Important config: `--show-encoding`, `ERROR-COUNT-8`, and large/small displacements with RIP-relative and scaled-index addressing. Integration role: validates instruction-table availability and 64-bit gating; risk is wrong opcode/prefix selection or accidental 32-bit acceptance.

## `sources/llvm-project/llvm/test/MC/X86/lkgs-intel.s`
Purpose: Intel-syntax counterpart of `lkgs-att.s`, ensuring parser and printer agree on `word ptr` forms and the same encodings. Important config: `-x86-asm-syntax=intel -output-asm-variant=1`. Integration role: syntax-parity coverage for a newer instruction; risk is Intel operand-order or memory-rendering drift.

## `sources/llvm-project/llvm/test/MC/X86/lwp-64-att.s`
Purpose: tests AMD LWP instructions (`llwpcb`, `slwpcb`, `lwpins`, `lwpval`) in 64-bit AT&T syntax. Important symbols are the immediate-heavy `lwpins/lwpval` examples and the 64-bit register/memory combinations. Integration role: verifies niche opcode tables with immediates embedded after ModRM; risk is operand-class confusion or broken 64-bit encodings.

## `sources/llvm-project/llvm/test/MC/X86/lwp-att.s`
Purpose: dual-mode LWP coverage for `i686` and `x86_64`, especially how 32-bit-address memory operands in 64-bit mode acquire an address-size prefix `0x67`. Important config: paired `CHECK-X86`/`CHECK-X64` expectations. Integration role: checks mode-sensitive addressing, not just opcodes; risk is missing `0x67` in x86_64 or accidental mode divergence.

## `sources/llvm-project/llvm/test/MC/X86/macho-reloc-errors-x86.s`
Purpose: negative Mach-O relocation test for 32-bit Darwin, covering undefined symbols in subtraction expressions and oversized scattered relocation addresses. Important symbols: `thing`, `thing2`, `defined`, `later`, plus a large `.space 0x1000000` to force `r_address` overflow. Integration role: validates Darwin relocation diagnostics; risk is accepting invalid expressions or emitting malformed scattered relocations.

## `sources/llvm-project/llvm/test/MC/X86/macho-reloc-errors-x86_64.s`
Purpose: negative Mach-O relocation coverage for 64-bit Darwin, checking unsupported absolute addressing, bad GOT/PLT/TLVP usage, identical-base subtraction, and unsupported PC-relative differences. Important symbols are `thing`, `thing2`, and modifiers `@GOT/@PLT/@TLVP`. Integration role: exercises relocation-expression validation before emission; risk is relaxed checking that would misencode Mach-O relocations.

## `sources/llvm-project/llvm/test/MC/X86/maskmovdqu.s`
Purpose: ensures `maskmovdqu` and `vmaskmovdqu` disassemble without a stray `addr32` in 32-bit mode and have stable encodings. Important config: both assembly-print and object-disassembly paths. Integration role: a focused regression on instruction printer noise; risk is mode-independent prefix printing leaking into i386 output.

## `sources/llvm-project/llvm/test/MC/X86/maskmovdqu64.s`
Purpose: 64-bit counterpart showing default no-`addr32` output and explicit `addr32` prefix retention when requested. Important symbols/config: plain and `addr32`-prefixed variants for both SSE and VEX forms. Integration role: validates explicit prefix round-tripping in x86_64; risk is losing or spuriously inventing address-size prefixes.

## `sources/llvm-project/llvm/test/MC/X86/mcpu-native.s`
Purpose: smoke test that `-mcpu=native` works on x86_64 hosts without emitting diagnostics. Important config: `REQUIRES: host=x86_64-...` and empty-stderr `FileCheck`. Integration role: guards host-CPU detection plumbing in MC; risk is unsupported-host warnings or probe failures surfacing on supported machines.

## `sources/llvm-project/llvm/test/MC/X86/movabs-large.s`
Purpose: tests when large absolute moffset operands force `mov` to canonicalize to `movabs`, and when smaller/sign-extended values stay as normal memory forms. Important configuration is `x86_64 --show-encoding`; visible cut points are `0x1234567890`, `0x12345678`, `0x7fffffff`, `0x80000000`, and `0xffffffff80000000`. Integration role: this is a selector test for address-size semantics and sign extension; risk is emitting the wrong opcode family or mishandling 32-to-64 address interpretation.

## `sources/llvm-project/llvm/test/MC/X86/movrs-att-64.s`
Purpose: covers scalar `movrs` in AT&T syntax across byte/word/dword/qword widths, classic REX and EVEX encodings, extended registers (`r16+`), RIP-relative addressing, and edge displacements. Important symbols are explicit `{evex}` forms and repeated displacement patterns `127/-128`, `268435456`, `291`, `-32(,%rbp,2)`. Integration role: validates mnemonic overloading to size-specific opcodes plus EVEX register-bank expansion; risk is wrong width selection or printer spelling (`movrsb/w/l/q`).

## `sources/llvm-project/llvm/test/MC/X86/movrs-avx10-att-64.s`
Purpose: tests AVX10 vector `vmovrs{b,d,q,w}` encodings in AT&T syntax for `zmm` destinations, masking, zeroing, and EVEX compressed-disp boundaries. Important symbols/config: `%zmm22`, `%k7`, `{z}`, and displacement limits `8128/-8192` or `-2048` with indexed addressing. Integration role: exercises EVEX tuple/displacement rules and mask decoration printing; risk is bad EVEX bits or incorrect disp8 scaling.

## `sources/llvm-project/llvm/test/MC/X86/movrs-avx10-intel-64.s`
Purpose: Intel-syntax mirror of AVX10 `vmovrs*` coverage, checking operand order and `zmmword ptr` rendering. Important config: `-x86-asm-syntax=intel -output-asm-variant=1`; same mask/zero and displacement cases as AT&T. Integration role: parser/printer parity for AVX10 loads; risk is Intel-specific memory or decoration formatting regressions.

## `sources/llvm-project/llvm/test/MC/X86/movrs-intel-64.s`
Purpose: Intel-syntax scalar `movrs` coverage matching the AT&T file, including EVEX extensions and forced `{evex}` RIP-relative forms. Important symbols: byte/word/dword/qword `ptr` annotations and extended registers like `r16b/r18/r20`. Integration role: syntax-parity and width-inference test for a new scalar family; risk is misparsed memory size keywords or EVEX register numbering issues.

## `sources/llvm-project/llvm/test/MC/X86/msrimm-64-att.s`
Purpose: covers immediate-form MSR instructions `rdmsr` and `wrmsrns` in AT&T syntax, and verifies they are rejected in 32-bit mode. Important config: `ERROR-COUNT-2` and encodings using `%r9` plus immediate `$123`. Integration role: validates 64-bit-only opcode exposure and operand ordering; risk is 32-bit leakage or swapped immediate/register handling.

## `sources/llvm-project/llvm/test/MC/X86/msrimm-64-intel.s`
Purpose: Intel-syntax mirror for immediate MSR forms, checking `rdmsr r9, 123` and `wrmsrns 123, r9`. Important config is the Intel parser/printer pipeline. Integration role: syntax-parity for the same feature; risk is operand-order mismatch between dialects.

## `sources/llvm-project/llvm/test/MC/X86/msrlist-64-att.s`
Purpose: simple encoding smoke test for zero-operand `rdmsrlist` and `wrmsrlist`, run through both AT&T and Intel pretty-printers. Important symbols are the fixed encodings `[0xf2,0x0f,0x01,0xc6]` and `[0xf3,0x0f,0x01,0xc6]`. Integration role: guards opcode-table registration; risk is mnemonic collision with related `wrmsrns`.

## `sources/llvm-project/llvm/test/MC/X86/no-elf-compact-unwind.s`
Purpose: verifies compact-unwind generation is Mach-O-only even when `.cfi_*` directives are present. Important symbols/config: function `__Z3barv`, `cfi_startproc/endproc`, and `MACHO` vs `ELF-NOT` checks. Integration role: object-format-specific unwind section policy; risk is accidentally emitting `__compact_unwind` for ELF.

## `sources/llvm-project/llvm/test/MC/X86/pad-for-align-debug.s`
Purpose: demonstrates that `-x86-pad-for-align=true` currently makes codegen differ based solely on presence of debug locations. Important config: compares `Inputs/pad-align-with-debug.s` and `...without-debug.s` under padded and default modes, with long instruction-stream checks. Integration role: regression documentation around alignment padding heuristics; risk is non-deterministic binaries tied to `.loc` metadata, which the comments call out as undesirable.

## `sources/llvm-project/llvm/test/MC/X86/padlock.s`
Purpose: checks VIA PadLock instruction encodings, specifically that `xstore` does not get an implicit `REP` prefix while the crypto/hash instructions do. Important symbols are `xcryptecb/xcryptcbc/xsha1/xsha256/montmul`. Integration role: verifies prefix policy attached to mnemonics, not just opcode bytes; risk is blanket prefix insertion.

## `sources/llvm-project/llvm/test/MC/X86/pbndkb.s`
Purpose: single-instruction smoke test for `pbndkb` in both syntax variants. Important config is the fixed encoding `[0x0f,0x01,0xc7]`. Integration role: ensures the instruction is registered and printer-stable; risk is accidental mnemonic removal or aliasing.

## `sources/llvm-project/llvm/test/MC/X86/pltoff.s`
Purpose: tests ELF `@PLTOFF` relocation assembly, object relocation kind `R_X86_64_PLTOFF64`, and size validation errors on narrower destinations. Important symbols: `puts@PLTOFF`, `.text@PLTOFF`, and the negative `movl` case behind `--defsym ERR=1`. Integration role: relocation-expression parsing and size checking; risk is wrong relocation kind or missing width diagnostics.

## `sources/llvm-project/llvm/test/MC/X86/pr22004.s`
Purpose: minimal regression that Intel-syntax `lea rax, qword ptr [rip + .L.str]` parses successfully. Important symbol is local label `.L.str` reference through RIP-relative addressing. Integration role: parser bug guard; risk is over-restrictive handling of `qword ptr` on `lea`.

## `sources/llvm-project/llvm/test/MC/X86/pr22028.s`
Purpose: checks immediate-width selection for `push` in Intel syntax across 16-bit and 32-bit modes. Important values: `0`, `-1`, `30`, `257`, `65536`, showing when `6a ib` vs `68 iw/id` forms are chosen. Integration role: immediate range logic by mode; risk is wrong truncation or suboptimal encoding selection.

## `sources/llvm-project/llvm/test/MC/X86/pr27884.s`
Purpose: parser regression for MASM-style integer suffixes under `-masm-integers=1`, including both `0B0h/0b0h` and `0A0h/0a0h`. Important config is `.intel_syntax` plus `llvm-mc ... -masm-integers=1`. Integration role: literal parser correctness; risk is case-sensitive or prefix/suffix ambiguity.

## `sources/llvm-project/llvm/test/MC/X86/pr28547.s`
Purpose: ensures inline comments and RIP-relative Intel syntax coexist with data definitions and AVX loads. Important symbols: label `ones`, `.float +1.0...`, and `vmovaps xmm15, xmmword ptr [rip+ones] # ...`. Integration role: parser robustness around positive float literals and trailing comments; risk is comment text confusing operand parsing.

## `sources/llvm-project/llvm/test/MC/X86/pr32530.s`
Purpose: regression for Intel `offset` expressions in immediates and memory addressing, including quoted symbol names and mixed offset arithmetic. Important symbols: `msg`, `offset msg`, `offset "msg" + 314159`, and the final store using both source and destination symbolic arithmetic. Integration role: validates Intel `offset` handling and canonical AT&T output; risk is symbol-vs-memory ambiguity or bad constant folding.

## `sources/llvm-project/llvm/test/MC/X86/prefetchit-non-rip-op.s`
Purpose: verifies `prefetchit0/1` still assemble for non-RIP-relative operands but emit a warning that only RIP-relative addresses are supported. Important config: paired stdout/stderr checks across many addressing shapes. Integration role: diagnostic-policy test rather than encoding test; risk is missing warnings, warning spam format drift, or hard errors replacing soft warnings.

## `sources/llvm-project/llvm/test/MC/X86/prefetchrst2-att-32.s`
Purpose: AT&T 32-bit encoding coverage for `prefetchrst2` with absolute, base, base+index, positive, and negative displacements. Important values include `485498096` and `-485498096`. Integration role: checks ModRM/SIB/displacement encoding for the new prefetch opcode; risk is absolute-address encoding mistakes.

## `sources/llvm-project/llvm/test/MC/X86/prefetchrst2-att-64.s`
Purpose: 64-bit AT&T coverage for `prefetchrst2`, focusing on absolute disp32 addressing, simple base, and indexed forms with signed byte displacements. Important symbols: `64(%rdx,%rax,4)` and `-64(%rdx,%rax,4)`. Integration role: x86_64 addressing validation for the same opcode; risk is incorrect 64-bit absolute addressing form or SIB construction.

## `sources/llvm-project/llvm/test/MC/X86/prefetchrst2-intel-32.s`
Purpose: Intel-syntax 32-bit `prefetchrst2` coverage mirroring the AT&T cases. Important forms: `byte ptr [esp + 8*esi + 268435456]`, `[2*ebp - 32]`, `[edx - 128]`. Integration role: syntax-parity and memory-printer stability; risk is Intel operand-size requirement regressions.

## `sources/llvm-project/llvm/test/MC/X86/prefetchrst2-intel-64.s`
Purpose: Intel-syntax x86_64 counterpart for `prefetchrst2`, including RIP-relative memory. Important config: `byte ptr [rip]` and large indexed displacements. Integration role: parity with AT&T plus RIP formatting; risk is wrong RIP-relative encoding or memory spelling.

## `sources/llvm-project/llvm/test/MC/X86/prefix-padding-32.s`
Purpose: checks the exact segment-prefix padding bytes chosen by `-x86-pad-for-align=1 -x86-pad-max-prefix-size=15` in 32-bit mode across many instruction/addressing combinations. Important symbols/config: `.p2align 8`, multiple `andl $foo, ...` forms on `%ecx/%esp/%ebp` with segment overrides and `data16/data32`. Integration role: validates the aligner’s prefix-selection heuristics and legal-prefix limits; risk is wrong prefix kind, incorrect count, or invalid padding on special base registers.

## `sources/llvm-project/llvm/test/MC/X86/prefix-padding-64.s`
Purpose: 64-bit version of prefix-padding coverage, including section switching and later `foo` symbol placement. Important config: `-mcpu=skylake`, `andq $foo, ...`, and distinct checks for `%rcx/%rsp/%rbp` plus segment overrides. Integration role: same alignment-padder validation in x86_64, where REX and address-size rules differ; risk is illegal prefix stacks or miscomputed align padding in non-default sections.

## `sources/llvm-project/llvm/test/MC/X86/pseudo-rex.s`
Purpose: verifies the `{rex}` pseudo-prefix can be requested explicitly and survives before instructions that do not otherwise need REX. Important examples: `{rex} addl %ebx, %ecx` and `{rex} popcnt %edi,%esi`. Integration role: parser/prefix-emitter support for explicit pseudo prefixes; risk is prefix dropping or reordering around mandatory prefixes like `f3`.

## `sources/llvm-project/llvm/test/MC/X86/rand-att.s`
Purpose: encoding coverage for `rdrand` and `rdseed` across 16/32/64-bit register widths and extended registers. Important symbols: `%ax/%eax/%rax/%r11w/%r11d/%r11`. Integration role: width-driven opcode/REX handling for random-number instructions; risk is bad REX.W or register-bank encoding.

## `sources/llvm-project/llvm/test/MC/X86/rao-int-att.s`
Purpose: 32-bit AT&T coverage for RAO-INT memory ops `aaddl/aandl/aorl/axorl` over varied memory addressing. Important values: large displacements, negative displacements, and different mandatory prefixes distinguishing the four mnemonics. Integration role: verifies the instruction family’s shared opcode with prefix-selected semantics; risk is mnemonic-to-prefix mixups.

## `sources/llvm-project/llvm/test/MC/X86/rao-int-intel.s`
Purpose: Intel-syntax mirror for the 32-bit RAO-INT operations, with `dword ptr` memory operands and register source last. Important config matches the AT&T file’s displacement set. Integration role: syntax-parity coverage; risk is operand-order confusion or missing size keywords.

## `sources/llvm-project/llvm/test/MC/X86/raoint-64-att.s`
Purpose: mixed x86_64/addr32 AT&T coverage for RAO-INT, testing both 64-bit `qword` forms on `%r9` and 32-bit-address forms that require `0x67` in long mode. Important symbols: `%rip` forms, `%esp/%esi` addressing under `0x67`, and prefix-selected `aadd/aand/aor/axor`. Integration role: checks address-size override interaction with a new instruction family; risk is omission of `0x67` or bad long-mode encodings.

## `sources/llvm-project/llvm/test/MC/X86/raoint-64-intel.s`
Purpose: Intel-syntax equivalent of the mixed-mode RAO-INT test, covering `qword ptr` and `dword ptr` memory ops in long mode. Important symbols mirror the AT&T file, including 32-bit-address operands like `[esp + 8*esi + ...]`. Integration role: long-mode Intel parser/printer parity; risk is address-size override mishandling in Intel syntax.

## `sources/llvm-project/llvm/test/MC/X86/register-assignment.s`
Purpose: exercises register-valued assembler variables and their use in instructions and `.if/.elseif` conditionals. Important symbols: `var_xdata = %rcx`, `unused_reg = %xmm0`, and error checks for comparing a register-valued symbol to an absolute integer. Integration role: tests expression typing in the assembler frontend; risk is treating registers as plain integers or breaking register aliases in conditionals.

## `sources/llvm-project/llvm/test/MC/X86/relax-insn.s`
Purpose: tiny relocation/relaxation sanity check that `pushw $foo` is preserved and assembled in an object context. Important symbol is global `foo`. Integration role: keeps push-immediate relocation handling from over-relaxing or misencoding; risk is changing instruction class during fixup.

## `sources/llvm-project/llvm/test/MC/X86/relax-offset.s`
Purpose: checks section sizes when `.skip after-before` references a label in another section and another section contains a jump back. Important symbols: `.text1/.text2`, `before`, `after`, `.Lint80_keep_stack`. Integration role: validates fragment size computation before relaxation across sections; risk is wrong `.skip` length due to unresolved cross-section offsets.

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive-elf-32.s`
Purpose: comprehensive ELF32 `.reloc` test, including named X86 relocations, BFD aliases, symbol/addend printing, and the fact that `Elf32_Rel` stores no addend in section contents. Important symbols: `.reloc .+2, R_386_NONE, .data`, `foo+4`, and hex check that `.data` remains zeroed. Integration role: relocation-directive parser/writer coverage; risk is wrong relocation kind mapping or mistakenly applying addends into data.

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive-elf-64.s`
Purpose: ELF64 `.reloc` coverage, including explicit addends in `Rela`, GOTPCRELX variants, and BFD relocation aliases. Important symbols: `foo`, `.data+2`, `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `R_X86_64_CODE_4_GOTPCRELX`. Integration role: validates 64-bit relocation emission and addend retention; risk is kind-mapping or addend-placement bugs.

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive-tlsgd.s`
Purpose: regression that fragment splitting does not break a TLSGD sequence with adjacent `.reloc`. Important symbols: `.Lbase`, repeated `nop`, `leaq tls@TLSGD(%rip), %rdi`, `callq __tls_get_addr@PLT`, and a trailing `.reloc .Lbase, R_X86_64_NONE, .Lbase`. Integration role: ties relocation grouping to instruction-fragment boundaries; risk is misplaced TLSGD/TLSDESC-related relocations when fragments split.

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive-with-inst-relocs.s`
Purpose: verifies `.reloc` entries interleave/group correctly with relocations already implied by instruction/data fixups. Important symbols: `.Lbase`, bytes containing `foo` and `bar`, and `.data` with `.long foo` plus manual `BFD_RELOC_64` relocations. Integration role: relocation ordering stability test; risk is sorting/grouping bugs that reorder manual vs implicit relocations.

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive.s`
Purpose: COFF `.reloc` directive coverage for 32-bit and 64-bit Windows, mapping textual reloc names (`dir32`, `secrel32`, `secidx`, `imgrel`) to machine-specific relocation types. Important symbol: `foo` and five `.long 0` placeholders receiving relocations. Integration role: validates MCExpr modifier handling and COFF writer mapping; risk is target-specific relocation misclassification.

## `sources/llvm-project/llvm/test/MC/X86/reloc-macho.s`
Purpose: checks that a same-section local subtraction `La-Lb` in Mach-O emits no relocation. Important symbols: section `foo,bar`, labels `La`, `Lb`. Integration role: minimal expression-folding test for Mach-O; risk is unnecessary relocation emission for resolvable differences.

## `sources/llvm-project/llvm/test/MC/X86/reloc-undef-global.s`
Purpose: tests how a global alias `bar = foo + 4` is represented when `foo` is undefined, comparing ELF and Mach-O relocation behavior. Important symbols: global `bar`, emitted `.long bar`. Integration role: symbol alias plus relocation semantics across formats; risk is losing the addend on ELF or resolving to the wrong symbol name on Mach-O.

## `sources/llvm-project/llvm/test/MC/X86/ret.s`
Purpose: exhaustive mode-sensitive mnemonic test for `ret/retn/lret` width suffixes, optional immediates, and legality in 16/32/64-bit modes. Important config: separate `X86-64/X86-32/X86-16` and `ERR64/ERR32/ERR16` checks. Integration role: validates suffix resolution, default widths, and mode gating; risk is accepting illegal suffixes or printing the wrong canonical mnemonic.

## `sources/llvm-project/llvm/test/MC/X86/rtm-att.s`
Purpose: smoke test for RTM instructions `xbegin`, `xend`, `xtest`, and `xabort`. Important symbol: branch target `.L0` for `xbegin`. Integration role: ensures control-flow immediate handling and fixed encodings for transactional memory; risk is bad relative fixup width or opcode regressions.

## `sources/llvm-project/llvm/test/MC/X86/segment-prefix.s`
Purpose: verifies explicit segment prefixes on string output instructions survive to object code in long mode. Important symbols: `cs/ds/es/fs/gs/ss outsl/outsw` inside `foo`. Integration role: printer/disassembler fidelity for unusual but legal segment-prefixed string ops; risk is prefix elision or canonicalization loss.

## `sources/llvm-project/llvm/test/MC/X86/sha512-32-att.s`
Purpose: AT&T 32-bit encoding coverage for `vsha512msg1`, `vsha512msg2`, and `vsha512rnds2`. Important symbols: `xmm`/`ymm` operand mixes showing distinct opcode-map usage. Integration role: ensures SHA512 instruction-table coverage in i686; risk is operand-type mismatches or mnemonic omission.

## `sources/llvm-project/llvm/test/MC/X86/sha512-32-intel.s`
Purpose: Intel-syntax mirror for the 32-bit SHA512 instructions. Important config: operand order `dest, src1, src2`. Integration role: dialect parity; risk is Intel ordering bugs for ternary vector ops.

## `sources/llvm-project/llvm/test/MC/X86/sha512-64-att.s`
Purpose: x86_64 AT&T coverage for SHA512 vector instructions with high registers like `%ymm12`. Important symbols: `vsha512msg1/2` and `vsha512rnds2`. Integration role: long-mode register-bank encoding check; risk is VEX prefix register-extension errors.

## `sources/llvm-project/llvm/test/MC/X86/sha512-64-intel.s`
Purpose: Intel-syntax counterpart of the 64-bit SHA512 file. Important config: same encodings with Intel operand order. Integration role: syntax parity and printer stability for extended registers.

## `sources/llvm-project/llvm/test/MC/X86/shuffle-comments.s`
Purpose: validates the semantic shuffle comments emitted by `llvm-mc` for many SSE/AVX shuffle/unpack/insert instructions and their memory forms. Important symbols: `palignr`, `pshufd`, `punpck*`, `shufps/pd`, `vinsertps`, with comments like `xmm1 = ...`. Integration role: disassembler/comment-generation quality test; risk is silently wrong lane annotations even when encodings remain correct.

## `sources/llvm-project/llvm/test/MC/X86/signed-coff-pcrel.s`
Purpose: checks signed PC-relative relocation emission in COFF for an instruction referencing `twop32-0b(%eax)`. Important symbols: label `0:`, data symbol `twop32`, and expected `IMAGE_REL_I386_REL32`. Integration role: relocation-kind choice for signed disp32 references on Windows; risk is absolute relocation emission or bad subtraction folding.

## `sources/llvm-project/llvm/test/MC/X86/sm3-att-32.s`
Purpose: AT&T 32-bit coverage for SM3 instructions `vsm3msg1`, `vsm3msg2`, and `vsm3rnds2` across register and varied memory operands. Important values: large displacements and immediate `$123` on `vsm3rnds2`. Integration role: validates ternary-vector-plus-memory encoding on i686; risk is wrong immediate placement or VEX form selection.

## `sources/llvm-project/llvm/test/MC/X86/sm3-att-64.s`
Purpose: x86_64 AT&T counterpart for SM3 instructions, including RIP-relative addressing and high registers `%xmm12/%xmm13`. Important symbols: repeated boundary displacements `2032/-2048` and indexed forms with `%r8/%r14`. Integration role: long-mode register and RIP-relative encoding coverage; risk is VEX prefix extension bugs.

## `sources/llvm-project/llvm/test/MC/X86/sm3-intel-32.s`
Purpose: Intel-syntax mirror for 32-bit SM3 coverage. Important config: memory operands are explicit `xmmword ptr` and immediate is last. Integration role: dialect parity for complex ternary instructions; risk is operand-order or size-keyword regressions.

## `sources/llvm-project/llvm/test/MC/X86/sm3-intel-64.s`
Purpose: Intel-syntax 64-bit SM3 coverage matching the AT&T file. Important symbols include `xmm12/xmm13`, RIP-relative memory, and immediate `123`. Integration role: syntax parity with extended registers and RIP-relative memory formatting.

## `sources/llvm-project/llvm/test/MC/X86/sm4-32-att.s`
Purpose: AT&T 32-bit coverage for SM4 key and round instructions in both `ymm` and `xmm` widths, with register and memory sources. Important displacement boundaries differ by width (`4064/-4096` for `ymm`, `2032/-2048` for `xmm`). Integration role: checks tuple-type-dependent displacement scaling and opcode forms; risk is using the wrong disp8 scaling for lane width.

## `sources/llvm-project/llvm/test/MC/X86/sm4-32-intel.s`
Purpose: Intel-syntax mirror for 32-bit SM4 `vsm4key4/vsm4rnds4` across `ymm` and `xmm`. Important config: explicit `ymmword/xmmword ptr` memory sizes. Integration role: syntax parity plus tuple-size rendering; risk is size mismatch between mnemonic width and memory annotation.

## `sources/llvm-project/llvm/test/MC/X86/sm4-64-att.s`
Purpose: x86_64 AT&T SM4 coverage for `ymm` and `xmm` widths, using high registers `%ymm12/%ymm13/%xmm12/%xmm13`, RIP-relative addressing, and width-specific displacement ranges. Integration role: validates VEX register extensions plus tuple scaling in long mode; risk is incorrect VEX.vvvv or disp8 scaling.

## `sources/llvm-project/llvm/test/MC/X86/sm4-64-intel.s`
Purpose: Intel-syntax mirror of the 64-bit SM4 VEX tests. Important symbols: `ymm12/ymm13`, `xmm12/xmm13`, and explicit `ymmword/xmmword ptr` operands. Integration role: dialect parity with high-register encoding.

## `sources/llvm-project/llvm/test/MC/X86/sm4-evex-32-att.s`
Purpose: 32-bit EVEX/AVX512-style SM4 coverage, testing `zmm` forms plus forced `{evex}` encodings for `ymm` and `xmm` widths. Important symbols: `{evex}`, `zmm3/zmm2`, and EVEX disp8 limits `8128/-8192` vs `4064/-4096` and `2032/-2048`. Integration role: verifies EVEX width-dependent tuple scaling and explicit EVEX selection; risk is falling back to VEX or mis-scaling compressed displacements.

## `sources/llvm-project/llvm/test/MC/X86/sm4-evex-32-intel.s`
Purpose: Intel-syntax mirror of the 32-bit EVEX SM4 test, preserving `zmm/ymm/xmmword ptr` distinctions and `{evex}` forcing. Integration role: syntax-parity coverage for explicit EVEX forms; risk is Intel parser or printer not retaining forced EVEX decoration.

## `sources/llvm-project/llvm/test/MC/X86/sm4-evex-64-att.s`
Purpose: x86_64 EVEX SM4 coverage across `zmm`, `ymm`, and `xmm` widths with high registers `%zmm22/%zmm23/%zmm24` and RIP-relative memory. Important note: the file intentionally repeats some `vsm4key4` groups, so it also guards duplicate-table stability. Integration role: broad EVEX encoding coverage in long mode; risk is register-bank or tuple-type bugs, especially with high-numbered registers.

## `sources/llvm-project/llvm/test/MC/X86/sm4-evex-64-intel.s`
Purpose: Intel-syntax counterpart of the 64-bit EVEX SM4 tests, with `zmm22/ymm22/xmm22` destinations and high-register memory/index cases. Integration role: syntax parity for the most register-dense SM4 forms; risk is operand-order or memory-size rendering drift for EVEX instructions.

## `sources/llvm-project/llvm/test/MC/X86/space-err.s`
Purpose: negative test that `.space -4` is rejected. Important config: exact diagnostic text `invalid number of bytes`. Integration role: assembler directive input validation; risk is silent wraparound or acceptance of negative sizes.

## `sources/llvm-project/llvm/test/MC/X86/sse4a-att.s`
Purpose: encoding smoke tests for SSE4a instructions `extrq`, `insertq`, `movntsd`, and `movntss`. Important symbols: both immediate and register forms of `extrq/insertq`. Integration role: ensures these AMD-specific mnemonics remain mapped correctly; risk is confusion with SSE2/SSE4.1 similarly named operations.

## `sources/llvm-project/llvm/test/MC/X86/stdcall.s`
Purpose: verifies Windows stdcall-decorated symbol names such as `_mystdcall@8` survive in objects for both MSVC and GNU triples. Important symbols: `_mystdcall@8`, `foo`, and a matching `retl $8` callee. Integration role: symbol mangling/acceptance test in MC, not ABI behavior itself; risk is assembler sanitizing `@` or dropping decoration.

## `sources/llvm-project/llvm/test/MC/X86/tbm-att.s`
Purpose: broad AT&T encoding coverage for TBM instructions like `bextr`, `blcfill`, `blci`, `blcic`, `blcmsk`, `blcs`, `blsfill`, `blsic`, `t1mskc`, and `tzmsk`, in both 32/64-bit register and memory forms. Important symbols: immediate `2814` for `bextr`, plus final address-size-prefix cases using `%edi` in long mode. Integration role: niche BMI/TBM instruction-table and prefix coverage; risk is mnemonic-table rot or incorrect address-size override on memory forms.

## `sources/llvm-project/llvm/test/MC/X86/tlsdesc-32.s`
Purpose: verifies 32-bit ELF TLS descriptor sequence assembly and relocation emission: `@tlsdesc` on `leal`, `@tlscall` on indirect `call`, then `%gs:0` add. Important symbols: TLS undefined symbol `a`, relocations `R_386_TLS_GOTDESC` and `R_386_TLS_DESC_CALL`. Integration role: TLS lowering correctness at MC level; risk is wrong relocation kinds or symbol typing not marked TLS.

## `sources/llvm-project/llvm/test/MC/X86/tlsdesc-64.s`
Purpose: 64-bit ELF TLS descriptor coverage, including normal `%rax` and high-register `%r16` sequences. Important symbols: relocations `R_X86_64_GOTPC32_TLSDESC`, `R_X86_64_CODE_4_GOTPC32_TLSDESC`, and `R_X86_64_TLSDESC_CALL`. Integration role: validates both classic and extended-register code models for TLSDESC; risk is choosing the wrong GOTPC32 flavor when EVEX/high registers force `CODE_4`.

## `sources/llvm-project/llvm/test/MC/X86/tlsdesc-x32.s`
Purpose: x32 ABI TLS descriptor coverage, showing 32-bit register use inside x86_64 mode and the resulting mixed prefixes (`40` REX, `67` addr-size). Important symbols: `lea a@tlsdesc(%rip), %eax`, `call *a@tlscall(%eax)`, and follow-up non-TLS `lea 0x1234(%rip), %eax`. Integration role: validates x32-specific register/addressing conventions; risk is treating x32 like pure x86_64 or pure i386.

## `sources/llvm-project/llvm/test/MC/X86/usermsr-64-att.s`
Purpose: covers user-mode MSR instructions `urdmsr` and `uwrmsr` in both immediate-indexed and register-indexed forms. Important symbols: `%r9` used as both data and MSR-selector register, and immediates `$123`. Integration role: tests new mnemonic family with two operand-shape classes; risk is mixing it with kernel MSR instructions or swapping operand classes.

## `sources/llvm-project/llvm/test/MC/X86/usermsr-64-intel.s`
Purpose: Intel-syntax mirror for user MSR instructions, checking `urdmsr r9, 123`, `urdmsr r9, r9`, `uwrmsr 123, r9`, `uwrmsr r9, r9`. Integration role: syntax parity for the same family; risk is operand-order bugs between immediate and register forms.

## `sources/llvm-project/llvm/test/MC/X86/validate-inst-att.s`
Purpose: negative operand-range validation for AT&T `int`, `inb`, and `outb` immediates. Important values: `65535` and `-129`, which exceed byte range. Integration role: frontend semantic validation; risk is truncating out-of-range immediates instead of rejecting them.

## `sources/llvm-project/llvm/test/MC/X86/validate-inst-intel.s`
Purpose: Intel-syntax negative validation for `int` out-of-range immediates and invalid memory operands to `loop/loope/loopne/jrcxz/jecxz/jcxz`. Important symbols: `WORD PTR [SYM+4]`, `BYTE PTR [128]`, `XMMWORD PTR [0]`. Integration role: checks that these branch/string-style mnemonics reject memory operands used only for size hints in other contexts; risk is over-permissive Intel parsing.

## `sources/llvm-project/llvm/test/MC/X86/variant-diagnostics.s`
Purpose: diagnostic test for invalid symbol variant `external@invalid`. Important config: exact caret placement under `invalid`. Integration role: keeps modifier parsing errors precise and user-facing; risk is generic parse errors obscuring variant validation.

## `sources/llvm-project/llvm/test/MC/X86/verify-callgraph-section.s`
Purpose: validates `.llvm.callgraph` section contents that associate temporary labels after indirect calls with MD5 hashes of callee type IDs. Important symbols: function `ball`, temp labels `.Ltmp0/.Ltmp1/.Ltmp2`, GOTPCREL loads of `foo/bar/baz`, and the custom `.section .llvm.callgraph,"o",@progbits,.text`. Integration role: checks object-level metadata layout for indirect-call type tracking; risk is label association drift or wrong hash/endian emission.

## `sources/llvm-project/llvm/test/MC/X86/vinsertps_decode.s`
Purpose: Intel-syntax decode/pretty-print regression for `insertps`/`vinsertps` comments and hex-immediate parsing (`0x0B0`). Important symbols: `%xmm29` high register in the third form and expected semantic comments. Integration role: combines parser acceptance with shuffle-comment generation; risk is comment mismatch or immediate parsing bugs.

## `sources/llvm-project/llvm/test/MC/X86/vpclmulqdq.s`
Purpose: encoding coverage for `vpclmulqdq` with register and varied memory operands, including stack offsets and large signed displacements. Important symbol/config: immediate `$1/$17`, `%ymm` operands, and indexed addressing with `%r14`. Integration role: validates VEX ternary immediate instruction encoding; risk is displacement or immediate placement errors.

## `sources/llvm-project/llvm/test/MC/X86/win-import-call-optimization.s`
Purpose: object-level COFF test for import-call sites plus a `.retplne` metadata section used to describe retpoline candidates. Important symbols: sections `nc_sect`, `tc_sect`, `.retplne`, labels `.Limpcall0/.Limpcall1`, and relocations against `__imp_a/__imp_b`. Integration role: ensures section data layout and relocations line up with the import-call optimization metadata consumer; risk is wrong section references/offsets or lost REL32 relocations after layout.

## `sources/llvm-project/llvm/test/MC/X86/wrmsrns.s`
Purpose: zero-operand `wrmsrns` smoke test across 32/64-bit modes and both syntax variants. Important config: fixed encoding `[0x0f,0x01,0xc6]`. Integration role: keeps the bare mnemonic distinct from the immediate-form tests; risk is aliasing with `wrmsrlist`.

## `sources/llvm-project/llvm/test/MC/X86/x86-16.s`
Purpose: extremely broad 16-bit-mode regression suite covering instruction aliases, mode-dependent default widths, moffset moves, control/debug register moves, string ops, far calls/jumps, segment pushes/pops, FPU aliases, descriptor-table ops, new instructions (`wbnoinvd`, `umonitor`, `movdir64b`, `enqcmd*`, `serialize`, `xsusldtrk/xresldtrk`), and many fixup-bearing forms. Important config: `-triple i386-unknown-unknown-code16 --show-encoding`; notable symbols include `L1`, `a`, and `nearer`. Integration role: this is the main compatibility net for 16-bit assembly semantics inside the X86 MC backend; risks are pervasive because width defaults, prefix emission (`0x66/0x67`), legacy aliases, and new-instruction availability can all regress independently.
