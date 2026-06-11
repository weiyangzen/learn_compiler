## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s` (chunk)

**Purpose:** This chunk is an assembler conformance corpus for AVX-512F on x86 in `gas`. It enumerates valid instruction forms rather than implementing logic: vector/scalar ops, compare predicates, mask-register ops, broadcasts, compressed-disp boundary cases, SAE/rounding modifiers, and both AT&T and Intel syntaxes.

**Important symbols/configuration visible here:**
- Syntax modes: the chunk begins in AT&T syntax and later switches with `.intel_syntax noprefix`.
- Register classes heavily exercised: `zmm`, `ymm`, `xmm`, GPRs (`eax`, `ebp`), and opmask regs (`k1`, `k5`, `k6`, `k7`).
- AVX-512 modifiers covered systematically:
  - masking and zeroing: `{%k7}`, `{%k7}{z}`
  - broadcast: `{1to8}`, `{1to16}`, `qword bcst`, `dword bcst`
  - embedded rounding / SAE: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, `{sae}`
- Encoding-boundary probes are explicit via comments like `# AVX512F Disp8` and paired offsets such as `8128/8192`, `1016/1024`, `508/512`, `-8192/-8256`, which are classic compressed-displacement edge cases.
- Instruction families represented include shifts/rotates, unpack/shuffle/permutation ops, reciprocal/sqrt approximations, scatter/compress/expand, integer/fp conversions, compare-predicate aliases, `kmovw`/`kandw`/`kshift*`, and large FMA/FMSUB/FNMADD matrices.

**Dependencies and integration role:**
- This source depends on the GNU assembler i386/x86-64 parser and EVEX encoder understanding AVX-512F operand forms and aliases.
- It also depends on the gas testsuite infrastructure outside this chunk to assemble the file and validate encodings/diagnostics.
- Integration-wise, this is regression coverage for operand parsing and encoding selection, especially where syntax, masking, broadcasts, immediate fields, and disp8 compression interact.

**Risks / things to watch:**
- The chunk is intentionally repetitive, so maintenance risk is silent omission or inconsistency across one operand variant in a family.
- Mid-file syntax switching raises parser-regression value, but also makes local edits easy to get wrong if operand order conventions are mixed.
- Compare mnemonics include both generic forms (`vcmppd`, `vcmpps`) and many predicate aliases (`vcmpeq_oqpd`, `vcmpnlt_uqps`, etc.); alias handling is a likely regression surface.
- This is only a partial view: it starts mid-stream and ends truncated on `vfnmsub132pd ... qword`, so any conclusions should be limited to visible coverage only.

**Study notes:**
- Read this as a matrix generator by hand: for each mnemonic family, the file walks register, masked, zero-masked, memory, broadcast-memory, disp8 edge, and immediate/rounding variants.
- The `Disp8` comments are the highest-signal parts for ABI/binary-tooling study because they target exact EVEX compressed-displacement encoding boundaries.
- The Intel-syntax half mirrors the AT&T half and is useful for spotting parser coverage rather than new semantic coverage.
- No control flow, labels, or callable symbols are visible here; the file’s value is purely as encoding/acceptance test data.
