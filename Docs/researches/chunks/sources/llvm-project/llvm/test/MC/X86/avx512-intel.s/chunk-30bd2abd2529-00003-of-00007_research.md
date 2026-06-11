## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`

This chunk is a partial view of a large LLVM MC assembler/disassembler regression test for AVX-512 Intel-syntax X86 instructions. It consists of assembly instructions paired with `// CHECK:` expectations for the canonical printed instruction and exact byte encoding. The visible content starts mid-file and ends mid-check, so top-level `RUN:` lines and file-wide setup are not visible here.

Important visible coverage includes AVX-512 vector shifts/rotates, arithmetic, compares, shuffles, permutations, conversions, reciprocal/sqrt/round/scale/fixup instructions, mask-register operations, compress/move/extract/narrowing stores, and unsigned conversion forms. Examples include `vpsrlvq`, `vpsrld/q`, `vpsubd/q`, `vptestmd/mq`, `vpxord/q`, `vrcp14*`, `vrsqrt14*`, `vsqrt*`, `vsub*`, `vucomis*`, `vpternlog*`, `vperm*`, `vprol*`, `vpror*`, `vrndscale*`, `vfixupimm*`, `vcvt*usi*`, `vcvttp*2udq`, `kandw`, `kmovw`, and multiple `vmov*` store forms.

The important “symbols” are not program symbols but instruction forms and assembler features being asserted:

- EVEX mask operands such as `{k1}` through `{k7}`.
- Zeroing modifiers `{z}`.
- SAE and rounding modifiers such as `{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`.
- Broadcast memory forms like `dword ptr [rcx]{1to16}` and `qword ptr [rcx]{1to8}`.
- High register encoding coverage using `zmm16`-`zmm30`, `xmm20+`, `r8`, `r13d`, etc.
- Displacement boundary cases for compressed EVEX disp8 scaling, for example `+8128` vs `+8192`, `-8192` vs `-8256`, `+1016` vs `+1024`, `+508` vs `+512`, and extraction/narrowing-specific limits like `+2032/+2048` and `+4064/+4096`.
- Intel memory syntax with explicit sizes: `zmmword ptr`, `ymmword ptr`, `xmmword ptr`, `qword ptr`, `dword ptr`, `word ptr`.

Dependencies are implicit in the visible test format: LLVM’s MC X86 assembler/disassembler and FileCheck-style matching. The exact checked encodings make this ABI/binary-tooling-relevant: any change to operand parsing, EVEX prefix bit selection, ModRM/SIB construction, displacement compression, immediate placement, mask encoding, or canonical printing can break this file.

Integration role: this file acts as a dense conformance fixture for X86 AVX-512 Intel-syntax assembly. It protects both accepted syntax and binary encodings across many instruction families, especially edge cases where EVEX prefix fields and compressed displacements are easy to regress.

Risks and maintenance notes:

- The file is highly mechanical; manual edits are error-prone because instruction text, check text, and byte encoding must stay synchronized.
- Boundary displacement cases are intentional and should not be “simplified”; they distinguish compressed disp8 encodings from full disp32 encodings.
- Similar-looking instructions differ by element width, memory broadcast scale, opcode byte, EVEX `W` bit, or prefix fields, so copy/paste changes can silently test the wrong encoding.
- Some forms use VEX encodings when no AVX-512-only modifier is present, while masked/SAE/high-register forms use EVEX; this mixed coverage is important.
- Because this chunk begins and ends mid-file, do not assume complete instruction-family coverage from this excerpt alone.
