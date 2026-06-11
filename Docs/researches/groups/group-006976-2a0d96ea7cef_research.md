## `sources/llvm-project/llvm/test/MC/X86/avx512cd-att.s`
- Purpose: MC-layer golden test for AVX-512CD AT&T syntax at full `zmm` width. It verifies that `llvm-mc` emits the exact EVEX encodings for conflict-detection and leading-zero-count instructions.
- Important symbols/configuration: the only harness is `// RUN: llvm-mc -triple x86_64-unknown-unknown --show-encoding %s | FileCheck %s`. Checked instruction families are `vplzcntq`, `vplzcntd`, `vpconflictq`, and `vpconflictd`.
- Dependencies: relies on LLVM’s X86 MC assembler, EVEX encoder, AT&T parser, and `FileCheck` output matching. The test assumes canonical pretty-printing of operands and decorators.
- Integration role: exercises masking (`{%kN}`), zero-masking (`{z}`), memory operands, indexed addressing, broadcast forms (`{1to8}`, `{1to16}`), and compressed-displacement boundaries such as `4064/4096`, `-4096/-4128`, `1016/1024`, and `-1024/-1032`. It also stresses high register numbers like `zmm27`.
- Risks: purely golden-byte testing, so it catches encoding regressions but not semantic/runtime issues. The file is repetitive, which makes accidental copy/paste mistakes or stale expectations harder to notice.
- Study notes: compare `q` vs `d` forms to see tuple-size effects on broadcast counts and displacement limits. EVEX prefix byte changes cleanly reflect mask selection, zeroing, and broadcast enablement.

## `sources/llvm-project/llvm/test/MC/X86/avx512cd_vl-att.s`
- Purpose: coverage companion for AVX-512CD with AVX-512VL enabled, validating `xmm` and `ymm` encodings rather than only `zmm`.
- Important symbols/configuration: same `llvm-mc` + `FileCheck` harness. Main symbols are `vplzcntq`, `vplzcntd`, `vpconflictq`, `vpconflictd`, plus `vpbroadcastmw2d`.
- Dependencies: same X86 MC/EVEX/FileCheck stack, but this file specifically depends on correct handling of VL-dependent EVEX length bits and mask-register source encoding for `vpbroadcastmw2d`.
- Integration role: confirms that the same instruction families encode correctly across narrower vector widths, with width-specific broadcast factors like `{1to2}`, `{1to4}`, and `{1to8}` and corresponding displacement cutoffs such as `2032/2048` for 128-bit qword tuple cases and `4064/4096` for 256-bit forms.
- Risks: still encoder-only coverage; no negative tests for rejected forms. Canonical text output matters here too, so printer changes can break tests without changing encoding.
- Study notes: this file is useful for learning how EVEX length selection changes between `xmm` (`0x08`-style prefixes) and `ymm` (`0x28`-style prefixes), and how broadcast tuple size shrinks with narrower VL forms.

## `sources/llvm-project/llvm/test/MC/X86/avx512dq-att.s`
- Purpose: very broad AVX-512DQ AT&T syntax encoding suite for full-width operations and related scalar/extract/insert/mask instructions. It is effectively a regression catalog for many EVEX forms under one feature group.
- Important symbols/configuration: same `llvm-mc`/`FileCheck` harness. Major instruction groups visible here include:
  - Arithmetic/logic: `vpmullq`, `vandpd`, `vandps`, `vandnpd`, `vandnps`, `vorpd`, `vorps`, `vxorpd`, `vxorps`
  - Mask ops: `kandb`, `kandnb`, `korb`, `kxnorb`, `kxorb`, `knotb`, `kmovb`, `ktestb`, `ktestw`, `kortestb`, `kaddb`, `kaddw`
  - Range/reduce: `vrange*`, `vreduce*`, scalar and vector, with `{sae}`
  - Conversions: many `vcvt*` forms between `pd/ps/qq/uqq`, including rounding controls like `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`
  - Data movement/shuffles: `vinsert*`, `vextract*`, `vpinsr*`, `vpextr*`, broadcast families, and `vfpclass*` including `*z` aliases
- Dependencies: LLVM X86 MC encoder/parser/printer, EVEX rounding-control support, mask-register encoding, alias canonicalization, and `FileCheck`.
- Integration role: this file ties together a large cross-section of ABI- and tooling-relevant operand classes: vector-vector, vector-memory, scalar memory, immediates, GPR/vector crossings, mask destinations, broadcast addressing, and extended registers (`r13d`, `r8`, high `zmm`). It heavily stresses compressed-displacement rules at multiple tuple sizes, for example `508/512`, `1016/1024`, `2032/2048`, `4064/4096`, and `8128/8192`.
- Risks: the size and repetition make maintenance expensive and make silent expectation mistakes easier to introduce. These checks validate exact printed text and bytes, so benign printer canonicalization changes can cause widespread churn. Coverage is broad but still does not prove decoder symmetry or execution semantics.
- Study notes: this is a strong reference for EVEX encoding patterns. In particular, it shows how tuple type drives displacement scaling, how `{sae}` and rounding modes reuse EVEX control bits, how alias spellings like `vfpclasspdz` print canonically as `vfpclasspd`, and how insert/extract instructions combine immediates with memory/GPR/vector operand classes.
