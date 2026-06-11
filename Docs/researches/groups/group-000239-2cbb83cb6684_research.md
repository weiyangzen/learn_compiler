## `sources/binutils-gdb/gas/testsuite/gas/i386/quoted2.s`
Tests quoted string literals that look like register names in `.data`, first in AT&T syntax then after `.intel_syntax noprefix`; key symbol is `quoted`; depends on GAS string/expression parsing and guards against lexing quoted `%ebx`/`eax`/`cr0`/`k0` as registers; study note: compare syntax-mode changes only affecting bare tokens, not quoted payloads.

## `sources/binutils-gdb/gas/testsuite/gas/i386/raoint.s`
Checks 32-bit RAO-INT mnemonics `aadd/aand/aor/axor` in AT&T and Intel forms; important configuration is the syntax switch plus memory-destination/register-source operand patterns; this integrates with opcode-table and operand-order parsing for new APX/RAO-INT encodings; risk is accepting wrong operand order or width.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rdpid.s`
Exercises `rdpid` in 32-bit text and again under `.code16`; `_start` is the only label; depends on mode-sensitive encoding and operand-size validation; integration role is ensuring the same mnemonic survives mode switches; risk is mismatched operand width when assembling in 16-bit mode.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rdrnd.s`
Covers `rdrand` on 16-bit and 32-bit GPRs in both syntaxes; `foo` anchors the test; depends on ISA-feature opcode recognition and register-width parsing; role is basic acceptance/disassembly coverage for hardware RNG instructions; risk is syntax-specific width aliasing.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rdseed.s`
Validates `rdseed` forms over 16/32-bit GPRs across syntax modes; key detail is that AT&T uses `%ax/%eax` while Intel uses `bx/ebx`, so the file tests width handling independently of a single register name; role is opcode/operand acceptance; risk is uneven register-class validation.

## `sources/binutils-gdb/gas/testsuite/gas/i386/reg-bad.s`
Negative test for invalid register names inside `lea` addressing expressions; there are no symbols besides implicit text; depends on register-token validation in memory operands; integration role is rejecting bogus `%xxx`-style names early; study note: both base and index positions are covered.

## `sources/binutils-gdb/gas/testsuite/gas/i386/reg.s`
Checks shift-by-immediate forms on `mm`/`xmm` destinations in both syntaxes, ending with `.p2align 4,0`; `_start` and the syntax switch are the main structure; role is one-register-operand parsing plus disassembly stability; risk is mixing MMX/SSE opcode families or Intel operand order.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rela.s`
Creates explicit relocations with `.reloc l, BFD_RELOC_64, q` and `.reloc q, BFD_RELOC_32, l`; key symbols are `_start`, `l`, and `q`, with aligned `.data`; this integrates assembler-emitted relocation records with linker expectations and is reused by `ld`; risk is target-format sensitivity and relocation-size mismatches.

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax-1.s`
Boundary test for unconditional `jmp` relaxation around `.fill` and `.p2align`; only local label `.LBB1_23` matters; depends on branch-size selection after padding/layout; integration role is exercising short-vs-near choice near alignment boundaries; risk is off-by-one layout bugs.

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax-2.s`
Same idea as `relax-1.s`, but for conditional `jne`; `.LBB0_43` is the branch target and `.fill` sizes are tuned to threshold behavior; role is conditional-branch relaxation coverage; risk is boundary instability when alignment padding changes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax-3.s`
Tests how symbol binding/visibility affect jump relaxation and relocation choice using `local`, `hidden_def`, `global_def`, `@PLT`, weak/hidden definitions and undefs; depends on ELF symbol attributes like `.global`, `.hidden`, `.weak`; role is assembler/linker integration for direct vs PLT-capable branches; risk is hidden-weak edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax-5.s`
Checks calls from `.init.text` to `printk@PLT` and plain `printk`, with the callee later defined in `.text`; configuration is section switching between init and normal text; role is section-aware call relaxation and PLT relocation selection; risk is special handling of init sections.

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax.s`
Mixes text and non-text sections, local jumps, string/fill padding, and a `.uleb128 .L1-.L0` across section switches; key items are `.gcc_except_table`, `.gnu.linkonce.t.blah`, and local labels `.L0`-`.L4`; role is relaxation with non-code references and linkonce sections; risk is offset computation when layout changes late.

## `sources/binutils-gdb/gas/testsuite/gas/i386/reloc.s`
Exercises immediate relocations through `mov`, `push`, `add`, `imul`, `lcall`, and `pushw`; symbol `foo` is both code label and relocation target; depends on opcode-specific relocation selection by operand width/form; integration role is basic 32-bit relocation coverage; risk is truncation differences between byte/word/long immediate encodings.

## `sources/binutils-gdb/gas/testsuite/gas/i386/reloc16.s`
Runs `@plt` references in `.code16` via `call`, `jz`, and `jmp`; label `plt` anchors the file; role is ensuring 16-bit mode still emits the expected PLT relocations and branch forms; risk is unusual PLT usage in non-32-bit code.

## `sources/binutils-gdb/gas/testsuite/gas/i386/reloc32.s`
Large relocation matrix for i386 using helper macros `bad` and `ill`, symbol `xtrn`, `_GLOBAL_OFFSET_TABLE_`, many TLS/GOT/PLT suffixes, and data directives down to `.byte`; role is comprehensive relocation taxonomy coverage for code and data expressions; dependencies are GAS relocation suffix parsing and conditional expected-failure gating; risk/study: `ill` marks known inconsistencies, so this file documents current behavior as much as intended behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/reloc64.s`
64-bit counterpart to `reloc32.s`, adding `movabs`, RIP-relative/EIP-relative forms, `@gotpcrel`, TLS relocs, `@gotplt`, gather-address corner cases, and mixed-size data directives; key macros remain `bad`/`ill`; role is x86-64 relocation coverage across absolute, PC-relative, GOT, TLS, and addend cases; risk is sign/zero extension and width-specific relocation rules.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rep-suffix.s`
Samples `rep`-prefixed string ops plus unusual `rep bsf/bsr/ret/nop` for disassembly with `-Msuffix`; `_start` is the only symbol; role is suffix-printing and prefix rendering rather than semantic execution; risk is ambiguous pretty-printing for prefixed non-string instructions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rep.s`
Enumerates `rep`/`repz` string instructions for byte/word/long widths and repeats the set under `addr16`; structure is a flat corpus ending with `.p2align 4,0`; role is prefix encoding/disassembly across address-size changes; risk is address-size override interacting with implicit operands.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rept.s`
Stress test for `.rept` expansion by emitting a very large zero-filled data object `_pad_data`; configuration is `.rept (0x40000*210)` and `.byte 0`; role is assembler scalability and repeated-directive correctness; risk is memory/time blowups in macro expansion.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rex-bad.s`
Negative REX test using suspicious `rex.w/r/b/x` prefixes plus high-8 registers and explicit `.insn rex` encodings; `_start` anchors the sequence; role is validating illegal REX combinations, especially `AH/CH` with REX present; risk is over-accepting legacy high-byte registers.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rex.s`
Positive REX corpus for `fxsave`, `add`, `nop`, explicit bytes, and standalone prefix-family spellings like `rex.WRXB`; role is parser/encoder coverage for REX modifiers and their attachment rules; study note: the trailing lone `rex` specifically checks that a previous REX token does not bleed into padding or the next instruction.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rexw.s`
Confirms cases where `REX.W` should be ignored on SSE/AVX extract/insert/movmsk/pmovmskb-style instructions in both syntaxes; `foo` is the anchor; integration role is preventing unwanted width promotion when a 64-bit destination register appears; risk is accidental reinterpretation of ignored `W` as semantic.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rmpquery.s`
Tests `rmpquery` with zero-operand and explicit multi-register forms in AT&T and Intel syntax; labels `att` and `intel` separate modes; role is acceptance for a newer SNP-family instruction with width variants; risk is confusing valid `eax`/`rax` source-width rules.

## `sources/binutils-gdb/gas/testsuite/gas/i386/rtm.s`
Covers RTM instructions `xabort`, `xbegin`, `xend`, and `xtest`, including numeric local labels `1:`/`2:`; role is transactional-memory opcode coverage plus label-relative branch encoding; risk is target displacement handling in `xbegin`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/se1.s`
Minimal SGX SE1 acceptance test for `encls`, `enclu`, and `enclv`; `_start` is the only symbol; role is opcode-table feature coverage; risk is purely feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/secidx.s`
Tests section-index relocations using `@secidx16` and `.secidx` across `.text`, `.data`, and `.rdata`; labels like `pre04`, `sam04`, `nex04`, and `ext24` are positioned deliberately with ASCII fillers; role is COFF/PE-style section-index relocation generation; risk is section-order sensitivity and 16-bit truncation.

## `sources/binutils-gdb/gas/testsuite/gas/i386/secrel.s`
Exercises `.secrel32` and `@secrel32` expressions, addends, `.equ six,6`, and a `SECREL32` LEA form; it spans `.text`, `.data`, and `.rdata`; role is section-relative relocation support for both directives and inline expressions; risk is addend folding and section-local arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/i386/segment.s`
Small test for moving segment registers to/from memory with and without explicit `w` suffixes; `.psize 0` and `.p2align` are cosmetic; role is segment-register operand parsing and aliasing (`mov` vs `movw`); risk is accidental size inference errors.

## `sources/binutils-gdb/gas/testsuite/gas/i386/separator.s`
Lexer torture test for commas, whitespace, comments, `/` vs `\` separators, and `{disp32}` prefixes; `.ifeq 1/2` chooses which block is active depending on slash comment semantics; role is token-separation robustness rather than ISA coverage; risk is mode-dependent comment parsing changing tokenization.

## `sources/binutils-gdb/gas/testsuite/gas/i386/serialize.s`
Single-instruction acceptance test for `serialize`; `_start` is the anchor; role is ensuring the mnemonic is recognized and encoded; risk is only feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sg.s`
Intel-syntax-only matrix of gather/scatter instructions over `xmm` destinations, element-size keywords (`dword/qword/xmmword`), and mask register `{k7}`; label `sg` anchors the corpus; role is operand-type validation for vector memory forms; risk is mismatching mnemonic to memory element size or scatter mask placement.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sha.s`
Broad SHA1/SHA256 instruction matrix with reg and memory operands, indexed addressing, immediate round selectors, and both syntaxes; `_start` is the driver; role is crypto opcode-table and operand-order coverage; risk is special-case parsing of three-operand `sha256rnds2`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sha512-inval.s`
Negative test marking illegal SHA512 memory-source forms for `vsha512msg1/msg2/rnds2`; role is semantic operand validation for newer crypto instructions; risk is accidentally accepting memory where only register sources are allowed.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sha512.s`
Valid SHA512 coverage in 32-bit mode for `vsha512msg1/msg2/rnds2` using `xmm`/`ymm` combinations in both syntaxes; role is baseline encoding acceptance for the feature; risk is width pairing between source and destination lanes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sib.s`
Extensive SIB-addressing test focused on special index `eiz`, all scales, symbolic scale expressions created via `.equ/.equiv/.eqv/.set`, and Intel equivalents; `.allow_index_reg` is important configuration; role is edge-case SIB encoding and expression parsing; risk is mishandling index-bit `100b` and quoted symbol names.

## `sources/binutils-gdb/gas/testsuite/gas/i386/simd.s`
Very large SIMD corpus spanning SSE/SSE2/SSE4-style ops, mixed memory widths, conditional `.ifndef use16`, and both syntaxes; `_start` is the anchor and the file is reused by `simd16.s`; role is general operand typing/disassembly coverage; risk is mode-sensitive address handling and many width-specific aliases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/simd16.s`
Simple wrapper that switches to `.code16` and includes `simd.s`; dependency is entirely the shared corpus; role is re-running the SIMD matrix in 16-bit mode; risk is inherited assumptions from the included file under a different address-size default.

## `sources/binutils-gdb/gas/testsuite/gas/i386/size-1.s`
Tests `@SIZE` relocations on global symbols `xxx/yyy/zzz`, including `.comm`, `.size`, and data expressions; role is SIZE32 relocation emission for global objects; risk is very large common sizes and addend folding.

## `sources/binutils-gdb/gas/testsuite/gas/i386/size-2.s`
Local-symbol/section version of the SIZE32 test, including `.text@SIZE`, `.data@SIZE`, and `.bss@SIZE`; key config is `.local zzz`; role is section-size and local-object size relocation coverage; risk is negative/additive section-size arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/i386/size-3.s`
Checks `@SIZE` relocations on global TLS objects in `.tbss` and `.tdata`; symbols `xxx` and `yyy` carry `.size`; role is TLS-aware symbol-size relocation handling; risk is interaction between TLS section class and size references.

## `sources/binutils-gdb/gas/testsuite/gas/i386/size-4.s`
Local TLS counterpart to `size-3.s`; no globals are exported; role is verifying the same SIZE32 behavior for local TLS objects; risk is local-symbol handling diverging from global TLS handling.

## `sources/binutils-gdb/gas/testsuite/gas/i386/size-5.s`
Uses function label `size` and `size@size` in code and data, including unary minus and expressions involving `val` and external `ext`; role is symbol-size expression support in relocatable expressions; risk is self-reference and negated-size parsing.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sizing.s`
Defines macro `insn` that assembles inside `.struct`, then records the resulting byte count via `.equiv`; `.Lis_64bit` branches between 64-bit-only and 16/32-bit-only cases; role is instruction-size metering for selected opcodes; risk is environment-dependent results and macro indirection obscuring what is being measured.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sm3.s`
Valid SM3 instruction matrix for `vsm3msg1`, `vsm3msg2`, and `vsm3rnds2` with reg and memory operands in both syntaxes; role is opcode-table and operand-order coverage for this crypto extension; risk is immediate placement and memory operand typing.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sm4.s`
Valid SM4 matrix across `xmm`/`ymm` widths for `vsm4key4` and `vsm4rnds4`, with both reg and memory sources and both syntaxes; role is feature coverage for lane-width overloads; risk is cross-width alias acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/i386/smap.s`
Tiny SMAP test for `clac` and `stac`; `foo` is the only symbol; role is opcode recognition; risk is only feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/smx.s`
Single-instruction SMX coverage for `getsec`; `foo` anchors it; role is mnemonic recognition; risk is feature gating only.

## `sources/binutils-gdb/gas/testsuite/gas/i386/snp.s`
SEV-SNP corpus gated by `.ifdef x86_64`, covering `pvalidate`, `psmash`, `rmpupdate`, `rmpadjust`, and `rmpread` in both syntaxes; labels `att` and `intel` separate syntax blocks; role is mode-conditional operand validation for SNP instructions; risk is differing valid widths between 32-bit and 64-bit modes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/solaris/cmov.s`
Tests Solaris-style conditional-move mnemonic spellings with dotted suffixes and width-bearing names, plus `fcmovu`; role is alternate parser alias coverage rather than encoding novelty; risk is dotted-suffix tokenization and size inference.

## `sources/binutils-gdb/gas/testsuite/gas/i386/space1.s`
Uses `.space` with unresolved symbol expression `foo`, arithmetic, and shifts; role is expression handling in space-allocation directives; risk is whether relocation-capable expressions are accepted uniformly in `.space`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse-check-error.s`
Harness file that simply includes `sse-check.s` with default SSE checking behavior; dependency is entirely the included corpus; role is diagnostic-path testing; risk is test outcomes depending on assembler default `.sse_check` mode.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse-check-none.s`
Sets `.sse_check none` before including `sse-check.s`; key configuration is the directive, not the instruction text; role is verifying suppression of feature diagnostics; risk is directive scope leaking or being ignored.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse-check.s`
Curated feature-diagnostic corpus spanning SSE through WideKL, with comments labeling each instruction family; `_start` anchors the matrix; role is checking feature warnings/errors rather than operand breadth; risk is feature categorization drift as opcode tables evolve.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse-noavx.s`
Lists SSE-family instructions that should not be AVX-promoted, mostly MMX/SSE, fences, and monitor/mwait; role is protecting conversion logic from overreach; risk is accidentally treating legacy-only instructions as VEX-capable.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2-16bit.s`
Switches to `.code16`, includes `sse2.s`, then adds a smaller set of SSE/SSE4-style forms in AT&T and Intel syntax; role is long tail 16-bit mode coverage for vector opcodes; risk is implicit address-size quirks in 16-bit mode.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2.s`
Broad SSE2 regression corpus covering arithmetic, comparisons, converts, masks, `mov*`, MXCSR, MMX/XMM overlap, and shift/padd/psub families; `foo` anchors the file; role is baseline opcode and operand-size coverage for SSE2; risk is high combinatorial surface and many legacy aliases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx-apx.s`
Massive `.sse_check warning` matrix using APX EGPR memory operands (e.g. `%r16`) with SSE2/SSE3/SSE4/GFNI/AES-style legacy mnemonics that should promote to AVX; role is integration between APX extended GPRs and SSE-to-AVX conversion; risk is incorrect template selection when legacy encodings cannot address EGPRs.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx-evex.s`
Forces `{evex}` on a very wide set of legacy vector instructions, including memory, register, immediate, and extract/insert forms; role is EVEX-promotion coverage for old SSE-family mnemonics; risk is accepting illegal EVEX attributes for instructions whose legacy semantics are narrower.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx.s`
Primary SSE-to-AVX promotion corpus in both syntaxes, with explicit non-converted `data16 ldmxcsr/stmxcsr` exceptions and huge coverage from AES to comparisons to integer vector ops; role is conversion heuristic regression testing; risk is instruction-specific exceptions and operand-order mismatches between syntaxes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse3.s`
Covers SSE3 instructions plus unusual `monitor/mwait` register forms and `addr16 monitor`; `foo` is the anchor and Intel syntax checks specific memory-operand spellings; role is SSE3 parser/encoding coverage; risk is relaxed acceptance of monitor/mwait operands in legacy modes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse4_1.s`
SSE4.1 corpus for blends, dot-products, extract/insert, `movntdqa`, `mpsadbw`, `pmovsx/zx*`, `phminposuw`, and `round*`, in both syntaxes; role is opcode and operand-form coverage; risk is implicit `xmm0` semantics in legacy `blendv*`/`pblendvb` shorthand.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse4_2.s`
SSE4.2 matrix for `crc32`, `pcmpgtq`, `pcmpestr*`, `pcmpistr*`, and `popcnt`; role is coverage for text-comparison and CRC/popcount mnemonics across sizes and syntaxes; risk is confusion between explicit width mnemonics and generic aliases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/ssemmx2.s`
Exercises XMM forms of many MMX2-era instructions and numerous memory/immediate variants in `.code32`; role is coverage for shared MMX/XMM opcode space and old SSE integer vector encodings; risk is alias confusion between MMX and XMM templates.

## `sources/binutils-gdb/gas/testsuite/gas/i386/ssse3.s`
SSSE3 matrix across `mm` and `xmm` registers for `phadd*`, `phsub*`, `pmaddubsw`, `pmulhrsw`, `pshufb`, `psign*`, `palignr`, and `pabs*`; role is family-wide opcode coverage; risk is immediate handling on `palignr` and shared MMX/XMM variants.

## `sources/binutils-gdb/gas/testsuite/gas/i386/stN.s`
Intel-syntax test under `.arch .no87` that still references `st` and `st(7)` in `mov`; label `stN` anchors it; role is tokenization of x87 register names when x87 is disabled and comparison against normal symbol syntax like `x(7)`; risk is treating `st` as an ordinary symbol or accepting FPU regs despite `.no87`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/string-bad.s`
Negative corpus for explicit string-instruction operands and bad `xlat` addressing in both syntaxes; `start` is the anchor; role is validating implicit-operand rules for `movs/stos/cmps/scas/ins/xlat`; risk is normalizing illegal explicit forms into legal encodings.

## `sources/binutils-gdb/gas/testsuite/gas/i386/string-ok.s`
Positive counterpart covering valid string-instruction spellings across `.code32/.code16/.code64` and both syntaxes, including segment overrides and alternate base registers; role is acceptance coverage for implicit-string operations; risk is mode-specific exceptions, especially `xlat` and explicit segment forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/sub.s`
Simple symbol-difference test `movw $bar-foo,%si` with `bar` in `.data`; role is relocation/expression folding for same-file symbol subtraction into a 16-bit immediate; risk is truncation if the distance exceeds 16 bits.

## `sources/binutils-gdb/gas/testsuite/gas/i386/suffix-bad.s`
Negative test for impossible mnemonic suffix combinations around `phaddd`; both syntax modes are covered; role is guarding against overpermissive suffix parsing; risk is parser heuristics accepting nonsense as aliases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/suffix.s`
Samples instructions whose disassembly suffixes matter (`iret*`, `sysret*`, `monitor/mwait`, VMX ops, `adcx/adox`) under `-Msuffix`; role is printer-side regression coverage; risk is ambiguous default width rendering.

## `sources/binutils-gdb/gas/testsuite/gas/i386/svme.s`
AMD SVM corpus using macro `do_args`, optional `.code16`, and conditional 64-bit/32-bit/16-bit blocks in both syntaxes; role is virtualization-instruction acceptance across widths and modes; risk is operand-size restrictions on `invlpga/vmload/vmrun/vmsave`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/svr4.s`
Checks escaped operator forms `\/`, `\%`, and `\*` in `.if`, immediate expressions, `.byte`, and `.equiv`; role is SVR4-compat expression parsing; risk is lexer confusion between escape handling and comments or line continuations.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tbm-16bit.s`
Wrapper that switches to `.code16` and includes `tbm.s`; dependency is the shared TBM corpus; role is rerunning TBM instruction coverage in 16-bit mode; risk is included address forms behaving differently under 16-bit defaults.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tbm.s`
Very large AMD TBM instruction corpus (`BEXTR`, `BLC*`, `BLS*`, `T1MSKC`, `TZMSK`) over many immediates and addressing modes; `_start` anchors the file; role is exhaustive opcode/addressing validation for the TBM extension; risk is immediate-range/sign handling and operand-template ambiguity.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tdx.s`
Single-instruction TDX test for `tdcall`; role is mnemonic recognition and encoding acceptance; risk is only feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tlbsync.s`
Single-instruction test for `tlbsync`; role is opcode-table coverage; risk is feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tls.s`
Focused i386 TLS relocation corpus using `@tlsgd`, `@tlsldm`, `@tlsdesc`, `@indntpoff`, `@gotntpoff`, `@gottpoff`, and `@tlscall`; `_start` contains canonical access sequences; role is assembler-side TLS relocation emission; risk is choosing the wrong relocation from similar-looking addressing forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tlsd.s`
PIC-style function `fn` builds `%ebx` as GOT base, then demonstrates `TLSGD`, `TLSLDM`, and `DTPOFF` sequences for `foo`, `bar`, and hidden `baz`; role is end-to-end dynamic TLS model assembly; risk is GOT setup correctness and tolerance of interleaved ordinary instructions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tlsnopic.s`
No-PIC main-binary TLS access using `%gs:0`, `@GOTTPOFF`, `@TPOFF`, `@NTPOFF`, and `@INDNTPOFF`; symbols include hidden `baz`/`var2`; role is local-exec and initial-exec sequence coverage; risk is ABI dependence on `%gs` and startup-TLS assumptions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tlspic.s`
PIC TLS IE model example with GOT setup and both `foo@GOTTPOFF(%ebx)` and `foo@GOTNTPOFF(%ebx)` patterns; `fn` preserves/restores `%ebx`; role is shared-library-style TLS access coverage; risk is differing semantics of address-vs-value sequences.

## `sources/binutils-gdb/gas/testsuite/gas/i386/tsxldtrk.s`
Minimal TSX load-tracking test for `xsusldtrk` and `xresldtrk`; `_start` anchors it; role is mnemonic acceptance for the extension; risk is only feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/unaligned-vector-move.s`
Checks assembler option behavior that can encode aligned-move mnemonics (`movaps/movapd/movdqa` and VEX/EVEX forms) as unaligned vector moves; role is encoding-policy regression rather than semantic instruction coverage; risk is mnemonic/encoding divergence surprising disassembly or users.

## `sources/binutils-gdb/gas/testsuite/gas/i386/unary.s`
Uses unary operators `+`, `-`, `!`, and `~` inside displacement expressions, including bracketed forms like `[!1](%eax)`; role is expression-parser precedence and unary folding in memory operands; risk is unusual logical-not and bitwise-not handling in address expressions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/unique.s`
Exercises ELF section attributes `unique,N` and COMDAT section groups via repeated `.section` directives; symbols `foo/bar/foo1/bar1/...` are distributed across unique section IDs; role is section-attribute emission and grouping behavior; risk is collisions between section names, COMDAT keys, and unique IDs.

## `sources/binutils-gdb/gas/testsuite/gas/i386/unspec.s`
Intentionally mixes incompatible vector widths and operand classes for AVX/FMA/gather-like instructions in both syntaxes; role is negative/unspecified-behavior coverage for operand consistency checks; risk is the assembler quietly accepting width-mismatched forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/unspec64.s`
64-bit negative/unspecified test for BMI2-style ops (`bextr/bzhi/sarx/shlx/shrx`) with mismatched operand widths; both syntaxes are covered; role is width-consistency validation in long mode; risk is incorrect implicit width promotion.

## `sources/binutils-gdb/gas/testsuite/gas/i386/user_msr-inval.s`
Negative test for illegal 32-bit `urdmsr`/`uwrmsr` using 64-bit extended registers; role is rejecting unsupported USER_MSR forms in 32-bit mode; risk is feature or mode gating being bypassed.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vaes.s`
Valid VAES round-instruction coverage over YMM operands and memory in both syntaxes; role is AVX AES encoding validation; risk is memory operand shorthand in Intel syntax mapping to the right width.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vex-lig-2.s`
Checks non-LIG VEX instructions under `-mavxscalar=256`, using `{vex3}` and `{store}` modifiers plus BMI/BMI2/TBM ops; role is ensuring scalar-width policy does not incorrectly widen instructions and that VEX2/VEX3 selection remains stable; risk is hidden dependence on assembler options during encoding.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vgather-check-error.s`
Harness that includes `vgather-check.s` with normal operand checking enabled; role is diagnostic-path testing for gather validation; dependency is the shared included file.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vgather-check-none.s`
Sets `.operand_check none` before including `vgather-check.s`; role is the same gather corpus with diagnostics suppressed; risk is directive scope not applying to included content.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vgather-check.s`
Intentional gather misuse corpus covering dest/index aliasing and AVX-512 gather index-width constraints; labels `vgather` and `avx512vgather` separate classic and masked forms; role is operand-consistency checker coverage; risk is VSIB validation accepting self-conflicting register selections.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vmfunc.s`
Tiny VMFUNC acceptance test with a trailing `nop`; role is simple mnemonic recognition; risk is feature gating only.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vmx.s`
Broad VMX corpus repeated with `.rept 2`, including control instructions plus `vmclear/vmptrld/vmptrst/vmxon/vmread/vmwrite` and a `.code16` switch inside the repetition; role is virtualization opcode coverage across modes and operand forms; risk is repeated mode switching and memory/register operand permutation handling.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vp2intersect-inval-bcast.s`
Negative test for invalid `{1toN}` broadcast counts on `vp2intersectd/q` in AT&T and Intel syntax; role is broadcast-rule validation; risk is over-accepting memory-broadcast spellings borrowed from other AVX-512 instructions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vp2intersect-warn.s`
Uses odd-numbered destination mask registers (`%k1/%k3/...`) to trigger warnings on `vp2intersectd/q`; role is semantic warning coverage beyond syntax acceptance; risk is warning generation drifting from policy.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vp2intersect.s`
Valid AVX-512 VP2INTERSECT coverage for `xmm/ymm/zmm`, plain memory, and legal broadcasts, then Intel `dword/qword bcst` spellings; role is baseline encoding and syntax-parity coverage; risk is mask-destination numbering conventions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/vpclmulqdq.s`
Tests `vpclmulqdq` with immediates, large displacements, and mnemonic aliases like `vpclmulhqhqdq`; role is carry-less multiply opcode coverage for YMM forms; risk is alias-to-immediate mapping and memory width inference.

## `sources/binutils-gdb/gas/testsuite/gas/i386/waitpkg.s`
WAITPKG corpus under `.rept 2` for `umonitor`, `umwait`, and `tpause`, including syntax switches and a later `.code16`; role is opcode and operand-count coverage for the extension; risk is mode-switch interactions inside repetition.

## `sources/binutils-gdb/gas/testsuite/gas/i386/wbnoinvd.s`
Single-instruction `wbnoinvd` acceptance test; role is mnemonic recognition for the write-back-no-invalidate instruction; risk is feature gating only.

## `sources/binutils-gdb/gas/testsuite/gas/i386/white.s`
Whitespace and case-folding torture test using mixed-case directives/mnemonics, spaced punctuation, segment syntax, and odd `st(1)` formatting; role is lexer robustness rather than ISA breadth; risk is brittle tokenization around prefixes, registers, and expressions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/wrap32.s`
Checks constant folding and 32-bit wraparound with immediates, memory immediates, arithmetic on `val`/`sym`, and `.long/.slong` data near wrap boundaries; role is expression evaluation and truncation/sign rules; risk is inconsistent folding between code and data paths.

## `sources/binutils-gdb/gas/testsuite/gas/i386/wrmsrns.s`
Minimal `wrmsrns` test in both AT&T and Intel syntax; role is opcode acceptance and syntax parity; risk is feature gating only.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-addend.s`
Tests GOT relocation addends in long mode via `foo@GOT + 4`, including Intel `offset foo@got + 4`; role is addend handling on GOT references across syntaxes; risk is assembler folding away or misclassifying the addend.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-addr32-bad.s`
Negative test for invalid 32-bit-addressing combinations in 64-bit mode, mixing `lea`, `%eax/%rax`, and symbolic `value`; role is enforcing `addr32` constraints; risk is accepting noncanonical long-mode address forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-addr32.s`
Valid long-mode `addr32` coverage using 32-bit base/index regs, `%eip`, absolute addresses, and `eiz` addressing; `.allow_index_reg` is significant; role is address-size override encoding coverage; risk is truncation or wrong relocation class for absolute references.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-adx.s`
Covers `adcx/adox` and explicit `adcxl/adoxl`/`adcxq/adoxq` forms in both 32-bit and 64-bit operand sizes, both syntaxes; role is ADX family parsing and encoding; risk is suffix handling and mixed stack/base register addressing.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-aes.s`
Long-mode AES corpus for `aesenc/dec/*last/imc/keygenassist` across mem/reg forms and both syntaxes; role is basic 64-bit AES opcode coverage; risk is minimal beyond syntax-order symmetry.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-1.s`
Layout-heavy branch-alignment case with many conditional and unconditional branches around filler instructions and local labels `.L_2/.L_3`; role is testing alignment heuristics for taken branches and jump sequences; risk is highly size-sensitive behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-2.s`
Alignment corpus focused on indirect `jmp/call` and direct `call foo`, with filler around each; role is branch-class-specific alignment testing; risk is treating indirect and direct transfers identically when they should differ.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-3.s`
Alignment test centered on calls to `__tls_get_addr` directly and via `@GOTPCREL`; role is verifying any special-case branch-alignment rules around TLS helper calls; risk is symbol-specific heuristics being over- or under-applied.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-4.s`
Tests alignment around `ret` and `ret $30` with trailing filler blocks; role is return-instruction alignment behavior; risk is differing treatment of plain and immediate-return forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-7.s`
Loop containing legacy `pcmpestrm` before `jo .L1`; role is alignment behavior when a long SSE4.2 instruction sits in front of a backward branch; risk is instruction-length effects on padding thresholds.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-8.s`
Same structure as `align-branch-7`, but with VEX `vpcmpestrm`; role is comparing alignment decisions for VEX vs legacy encodings; risk is length-model differences.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-9.s`
Multiple local loops under `.p2align 4,,15`, using different branch types and spacing; role is testing padding-limit and branch-alignment interactions over several targets; risk is max-skip handling.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amdfam10.s`
AMD Fam10 feature corpus for `lzcnt`, `popcnt`, `extrq`, `insertq`, `movntsd`, and `movntss` in both syntaxes; role is long-mode AMD-extension coverage; risk is overloaded `extrq/insertq` immediate-vs-register forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-avx512.s`
Valid AMX-AVX512 row-conversion and `tilemovrow` tests combining `tmm`, `zmm`, and either GPR or immediate selectors, in both syntaxes; role is coverage for the AMX/AVX-512 bridge instructions; risk is selector operand overloading and tile-register numbering.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-bad.s`
Handcrafted illegal AMX encodings with `.insn`, covering wrong VEX `W/L/R/B/VVVV`, bad `tileloadd` R/M usage, and duplicate-TMM restrictions; role is byte-level validator of decoder constraints; risk is low-level prefix semantics changing underneath.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-complex-bad.s`
Byte-level negative tests for AMX-COMPLEX `tcmmimfp16ps` using illegal VEX field combinations; role is enforcing encoding constraints for the new family; risk is the assembler accepting raw encodings that should be rejected.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-complex-inval.s`
Semantic negative test for invalid repeated `tmm` operands on `tcmmimfp16ps` in both syntaxes; role is reg-distinctness validation; risk is syntax layer accepting forms that semantic checks must reject.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-complex.s`
Positive AMX-COMPLEX corpus for `tcmmimfp16ps` and `tcmmrlfp16ps` using several `tmm` triples in both syntaxes; role is baseline feature acceptance; risk is only operand-order reversal between AT&T and Intel.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp16-bad.s`
Uses `.insn` to encode illegal `tdpfp16ps` variants with wrong VEX bits; role is byte-level constraint checking for AMX-FP16; risk is prefix-field validation drift.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp16-inval.s`
Negative semantic test for duplicate-register `tdpfp16ps` forms in both syntaxes; role is reg-distinctness enforcement for FP16 tile multiply; risk is missing semantic diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp16.s`
Minimal positive test for `tdpfp16ps` in AT&T and Intel syntax; role is baseline AMX-FP16 opcode acceptance; risk is minimal.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp8-bad.s`
Byte-level negative corpus for AMX-FP8 families (`tdpbf8ps`, `tdpbhf8ps`, `tdphbf8ps`, `tdphf8ps`) enforcing distinct tile registers via `.insn`; role is encoding/semantic guardrails; risk is duplicate-TMM checks not being uniformly shared across mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp8-inval.s`
Semantic invalid-operand test for the same FP8 tile instructions using repeated source/dest registers; role is human-readable negative coverage complementary to the `.insn` file; risk is partial enforcement of distinct-register constraints.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp8.s`
Positive AMX-FP8 corpus over four mnemonics and two register triplets, then Intel equivalents; role is baseline coverage for the new FP8 tile ops; risk is only operand-order translation.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-inval.s`
Broad AMX negative test for illegal RIP-relative/SIB memory, wrong register classes (`xmm`/`tmm` misuse), and duplicate-tile operands, in both syntaxes; role is semantic validation across the core AMX instruction set; risk is multiple failure reasons competing in diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-movrs.s`
Positive tests for `tileloaddrs` and `tileloaddrst1` using complex 64-bit addressing and both syntaxes; role is acceptance coverage for AMX-MOVRS load forms; risk is distinguishing `rs` vs `rst1` encodings.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-tf32-bad.s`
`.insn`-based negative tests for `tmmultf32ps` with duplicate tile registers; role is byte-level enforcement of operand distinctness; risk is semantic checks being absent in raw-encoding paths.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-tf32-inval.s`
Human-readable invalid forms of `tmmultf32ps` with repeated registers; role is semantic negative coverage; risk is inconsistent diagnostics vs the `.insn` variant.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-tf32.s`
Positive AMX-TF32 test for `tmmultf32ps` in both syntaxes and two register triplets; role is baseline feature coverage; risk is minimal.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-transpose-apx.s`
With `.arch .amx_transpose`, tests APX-F/EGPR-addressable transpose load mnemonics `t2rpntlvwz0/1*` using `%r31`; role is integration coverage between AMX-TRANSPOSE and APX extended registers; risk is new-addressing support only existing on EVEX-promoted forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-transpose-bad.s`
`.insn` negative tests for transpose compute mnemonics with duplicate tile registers; role is byte-level validation of distinct-register rules in the transpose extension; risk is incomplete sharing of operand checks.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-transpose-inval.s`
Semantic negative test for illegal `rs/rst1` forms, unsupported RIP-relative transpose loads, bad tile numbers, and duplicate tile operands under `.arch .amx_transpose`; role is broad invalid-usage coverage; risk is interactions between feature enablement and operand diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-transpose.s`
Full positive corpus for AMX-TRANSPOSE: `ttdp*`, `ttransposed`, `t2rpntlvwz*`, conjugate ops, `ttcmm*`, and `ttmmultf32ps`, in both syntaxes; role is baseline coverage for the whole extension; risk is combinatorial breadth across memory and tile-register forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx.s`
Core AMX test for `ldtilecfg/sttilecfg`, `tdp*`, `tileloadd/tileloaddt1`, `tilestored`, `tilerelease`, and `tilezero` with both 32-bit and 64-bit address registers in long mode; role is foundational tile-instruction parser/encoder coverage; risk is acceptance of 32-bit base/index forms where long-mode semantics are special.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-ccmp-ctest-inval.s`
Negative APX_F test for malformed `{dfv=...}` attributes, unsupported SCC condition codes, and illegal `sett/setf`; role is parser and semantic validation for new conditionally-updating compare/test families; risk is attribute grammar becoming too permissive.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-ccmp-ctest.s`
Huge APX_F corpus for `ccmp*` and `ctest*` with many `dfv=` flag-vector combinations, size variants, memory/register forms, EGPRs, condition-code aliases, and Intel equivalents; role is flagship coverage for this new instruction family; risk is complex flag-vector semantics and alias normalization across syntaxes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-cfcmov.s`
Covers APX conditional moves with `cfcmov*` plus promoted `cmov*` three-operand forms, then expands all condition codes with `.irp`; both syntaxes are included; role is validating EVEX-promoted/NDD conditional-move semantics and aliases; risk is source/dest order confusion and overlap with legacy CMOV rules.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-egpr-inval.s`
Very broad negative corpus showing where APX EGPRs must not be accepted: feature-disabled base instructions, legacy SSE/AVX/VEX forms, XSAVE-family mem operands, and `{vex}` uses; role is cross-feature gating for r16-r31; risk is accidental promotion admitting EGPRs into unsupported templates.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-egpr-promote-inval.s`
Negative tests for EVEX-promoted/APX-enabled instructions when the underlying feature is disabled (`movbe`, `ept`, `kmov*`, `bmi/bmi2`) plus some VEX insert/extract/broadcast cases; role is ensuring promotion does not bypass feature checks; risk is arch-state leakage.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-egpr.s`
Positive test showing existing EVEX instructions can use APX EGPRs in dest-mem, src-mem, dest-reg, src-reg, broadcast, SAE, masking, and disp8 contexts; role is integration coverage between EVEX and extended GPRs; risk is template selection on dual-encoded instructions like `vmovq`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-promoted-bad.s`
Handcrafted illegal EVEX-promoted encodings for APX features, including wrong `pp/mm/U/L/z/aaa/b/ND/nf`, bad `{evex}` unary encoding, illegal `pop2`, and malformed `ccmps`; role is low-level prefix/field validation; risk is raw-byte tests becoming stale if encoding rules evolve.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-promoted.s`
Massive positive APX EVEX-promoted corpus spanning RAO-INT, BMI/BMI2, many `cmp*add` atomics, `crc32`, `enqcmd*`, `invept/invpcid/invvpid`, `kmov*`, `movbe`, `movdir*`, `movrs`, tile cfg/load/store variants, and `wrss*`, in both syntaxes; role is the main integration test for EVEX promotion plus APX EGPR addressing; risk is cross-feature interaction and preserving correct relocation/operand-size behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-inval.s`
Negative APX_F file targeting illegal NF usage, forbidden prefix combinations, invalid APX forms of legacy ops, and EVEX/high-byte-register conflicts (`%ah`); role is semantic validation of APX-specific prefixes and operand rules; risk is prefix-combination logic becoming inconsistent.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-jmpabs-inval.s`
Byte-level negative tests for `jmpabs` encodings using forbidden legacy prefixes and bad REX2 bit patterns; role is validating that this new control-transfer format is tightly constrained; risk is fallback acceptance as plain `mov`-like opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-jmpabs.s`
Positive test for `jmpabs` to symbol and several immediates in both syntaxes; role is baseline acceptance of APX absolute-jump syntax and immediate-width selection; risk is sign/width handling for large constants.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-ndd-optimize.s`
APX NDD corpus deliberately shaped so the assembler can optimize back to shorter legacy encodings when destination choices permit; role is encoding-optimization regression coverage, not just acceptance; risk is optimizer changing semantics while stripping EVEX/NDD state.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-ndd.s`
Main positive APX NDD coverage for arithmetic, `adcx/adox`, `cmov`, unary ops, shifts/rotates, `imul`, `shld/shrd`, memory destinations, and `{load}/{store}` tags; role is broad three-operand APX semantic and encoding validation; risk is operand-order complexity, especially with mixed memory/register destinations.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-nf.s`
Extremely large APX `{nf}` corpus covering arithmetic, BMI/BMI2, unary ops, div/imul, shifts, rotates, `shld/shrd`, `lzcnt/popcnt/tzcnt`, both syntaxes, and an `optimize` subsection; role is comprehensive no-flags-prefix coverage and optimization-boundary documentation; risk is huge combinatorial surface where one encoding shortcut can regress many cases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-push2pop2-inval.s`
Negative test for `push2/push2p/pop2/pop2p` with wrong widths, forbidden `%rsp` participation, and duplicate destinations; role is semantic validation for paired-stack APX ops; risk is stack-pointer special cases being overlooked.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-push2pop2.s`
Positive paired-stack APX corpus for `push2/push2p/pop2/pop2p` over standard and extended GPRs in both syntaxes; role is baseline coverage for the new paired stack instructions; risk is AT&T vs Intel operand-order reversal.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-pushp-popp-inval.s`
Negative tests proving `pushp/popp` are not legal on 32-bit registers or memory operands; role is validating restricted operand classes for the new stack ops; risk is parser accepting them as normal `push/pop`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-pushp-popp.s`
Minimal positive test for `pushp`/`popp` on `rax` and `r31`; role is baseline APX stack-op acceptance; risk is minimal.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-rex2.s`
Core REX2 coverage showing effects of M/R4/X4/B4/W and older R3/X3/B3 bits using registers up to `r31`, SIB cases, and explicit legacy `rex.*` prefixes; role is validating the extended-register encoding substrate APX depends on; risk is any bitfield mapping bug cascading into many other tests.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-zu-inval.s`
Negative APX ZU test for bad `imulzu*` spellings/widths and illegal `setzu*` destinations or condition codes; role is enforcing the subset of forms that may carry ZU semantics; risk is new aliases being accepted too broadly.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-zu.s`
Positive APX ZU coverage for `imulzu` and `setzu*` in both syntaxes, plus contrasting `{nf}` and `{evex}` plain `imul`/`setg` forms marked as `ZU=0`; role is validating the dedicated ZU encodings and that nearby non-ZU forms stay distinct; risk is conflating EVEX presence with ZU semantics.
