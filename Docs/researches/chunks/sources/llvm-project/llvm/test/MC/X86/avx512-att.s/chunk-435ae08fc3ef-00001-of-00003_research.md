## `sources/llvm-project/llvm/test/MC/X86/avx512-att.s`

This is an LLVM MC assembler regression test for AVX-512 AT&T-syntax x86 encoding. The `RUN` line pipes the file into `llvm-mc -triple x86_64-unknown-unknown --show-encoding` and checks the printed assembly plus byte encodings with `FileCheck`.

Important coverage in this chunk includes AVX-512 ZMM/XMM/YMM instructions, mask registers, EVEX prefix behavior, memory addressing, broadcasts, rounding/SAE modifiers, and compressed displacement boundaries. The test repeatedly pairs source instructions with `// CHECK:` expectations, making each instruction both an assembly syntax case and an exact machine-code encoding case.

Notable instruction groups visible here include floating-point arithmetic (`vaddpd`, `vaddps`, `vdiv*`, `vmul*`, `vsub*`, `vsqrt*`, `vmax*`, `vmin*`), integer vector arithmetic and logic (`vpadd*`, `vpsub*`, `vpand*`, `vpor*`, `vpxor*`, `vpmul*`), comparisons (`vpcmp*`, `vpcmpeq*`, `vcmppd`, `vcmpps`), broadcasts and conversions (`vbroadcast*`, `vpbroadcast*`, `vpmovsx*`, `vpmovzx*`, `vpmov{s,u}*`), mask-register operations (`kandw`, `kandnw`, `korw`, `kxnorw`, `kxorw`, `knotw`, `kmovw`), and insert/extract/permutation cases (`vinserti32x4`, `vextracti32x4`, `vextracti64x4`, `valignq`, `vpermil*`).

The file depends on LLVM’s lit test runner conventions, `llvm-mc`, and `FileCheck`. It is not normal executable assembly; it is a declarative test input where comments are part of the verification contract. The `--show-encoding` output is the ABI/tooling-relevant artifact under test.

A major integration role is guarding X86 MC encoding tables and parser behavior for AT&T syntax. It validates high-register encodings (`%zmm16`-`%zmm31`, `%r13d`, `%r14`, etc.), mask and zeroing modifiers (`{%kN}`, `{z}`), broadcast modifiers (`{1to8}`, `{1to16}`), rounding modes (`{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`), SAE-only forms (`{sae}`), immediate operands, and both register and memory forms.

The displacement tests are especially important. Values such as `8128`/`8192`, `508`/`512`, `1016`/`1024`, `2032`/`2048`, and `4064`/`4096` check the transition between EVEX compressed 8-bit displacement and full 32-bit displacement forms for different element sizes and memory tuple types. Negative boundary pairs like `-8192`/`-8256` and `-512`/`-516` perform the same check in the negative direction.

Risks when editing this file are mostly precision risks: small syntax changes can alter parser coverage, and one byte in an expected encoding can silently change the tested EVEX prefix semantics. Some checks intentionally use broad patterns like `{{.*}}` or only match the mnemonic, while most match exact bytes; changing these affects how tightly the test constrains disassembly formatting versus encoding.

Study notes: read each block as a table-driven encoding probe. The repeated structure is usually register form, masked form, masked-zero form, memory form, indexed memory form, broadcast memory form, then compressed-displacement boundary cases. This chunk is only the first part of the file, so conclusions should stay limited to the visible AVX-512 AT&T encoding cases shown here.
