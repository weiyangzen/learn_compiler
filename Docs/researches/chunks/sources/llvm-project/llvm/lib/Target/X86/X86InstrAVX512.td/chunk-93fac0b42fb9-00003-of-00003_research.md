## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td`

This chunk is a large TableGen slice defining AVX-512 X86 instruction records, encodings, scheduling classes, and SelectionDAG patterns. It is not ordinary runtime code; it feeds LLVM TableGen to generate assembler/disassembler, instruction selection, encoding, and scheduling metadata for the X86 backend.

Important symbols and instruction families include:

- Truncation and extension moves: `avx512_trunc_*`, `VPMOV*`, `VPMOVZX*`, `VPMOVSX*`, with special `NoVLX`/`NoBWI` fallback patterns.
- Gather/scatter and prefetch: `VGATHER`, `VPGATHER`, `VSCATTER`, `VPSCATTER`, `VGATHERPF*`, `VSCATTERPF*`.
- Mask/vector conversion: `VPMOVM2*`, `VPMOV*2M`, plus lowering through 512-bit forms when VLX is unavailable.
- Compress/expand: `VPCOMPRESS*`, `VCOMPRESS*`, `VPEXPAND*`, `VEXPAND*`, including memory compressing stores and expanding loads.
- FP immediate/SAE operations: `VREDUCE`, `VRNDSCALE`, `VGETMANT`, `VRANGE*`, `VFIXUPIMM*`.
- Shuffle/alignment: `VSHUFF*`, `VALIGN*`, `VPALIGNR`, `VUNPCK*`, `VSHUFPS`, `VSHUFPD`.
- Integer unary/vector ops: `VPABS`, `VPCONFLICT`, `VPLZCNT`, `VPOPCNT`, `VPSADBW`, byte shifts.
- Ternary logic: `VPTERNLOGD/Q`, with several `SDNodeXForm` immediate remappers for operand-order canonicalization.
- Crypto and polynomial ops: `VAES*`, `VPCLMULQDQ*`.
- Feature extensions: VBMI2 funnel shifts/rotates/compress/expand, VNNI dot-product ops, BITALG, GFNI, BF16, AVX512-FP16 conversions and complex FP16 FMA/multiply ops.

Key configuration is predicate-driven. Instruction availability is gated with `HasAVX512`, `HasVLX`, `HasBWI`, `HasDQI`, `HasCDI`, `HasVPOPCNTDQ`, `HasVAES`, `HasVPCLMULQDQ`, `HasVBMI2`, `HasVNNI`, `HasBITALG`, `HasGFNI`, `HasBF16`, `HasFP16`, plus negative predicates like `NoVLX` and `NoBWI`. Encoding and ABI-relevant modifiers include `EVEX`, `EVEX_V128/256/512`, `EVEX_CD8`, `EVEX_B`, `EVEX_K`, `EVEX_RC`, `REX_W`, `WIG`, `VVVV`, `T_MAP5`, `T_MAP6`, `PD`, `XS`, `XD`, `TA`, and `TB`.

Dependencies are mostly TableGen abstractions defined elsewhere in the X86 backend: `AVX512_maskable*`, `AVX5128I`, `AVX512Ii8`, `X86VectorVTInfo`, `AVX512VLVectorVTInfo`, register classes such as `VR128X`, `VR256X`, `VR512`, mask classes such as `VK*`, memory operands such as `i128mem`/`f128mem`, and SelectionDAG nodes/fragments such as `X86vtrunc`, `X86vmtrunc`, `X86VAlign`, `X86vpternlog`, `X86cvt*`, `loadv*`, `Pat`, and `PatFrag`.

Integration role: this file maps LLVM IR/DAG forms to concrete AVX-512 opcodes, operand layouts, mask forms, memory/broadcast forms, compressed displacement scaling, and scheduling models. The many multiclasses enforce consistency across element widths and vector lengths, while explicit `Pat` rules cover legalization gaps, intrinsic sequences, and optimized instruction selection.

Risks and maintenance hotspots:

- Predicate combinations are fragile; incorrect `HasVLX`, `NoVLX`, `HasBWI`, or `NoBWI` gating can select illegal instructions.
- Immediate transforms for `VPTERNLOG` and `VALIGN` are bit-sensitive; small mistakes silently change semantics.
- Mask passthrough versus zeroing forms rely on precise `rrk`/`rrkz`/`rmk`/`rmkz` naming and operand order.
- Several comments mark scheduling uncertainty with `FIXME`; generated scheduling may be approximate.
- FP16/BF16 sections use many aliases and special patterns because destination sizes and assembler spelling differ by width; assembler/disassembler regressions are plausible if edited carelessly.

Study notes: read this as declarative compiler backend code. Track each multiclass by the dimensions it abstracts: opcode, mnemonic, vector width, element width, feature predicate, memory form, mask form, and DAG node. For behavior changes, tests should cover instruction selection, assembly syntax, disassembly, feature gating, masked/zero-masked variants, broadcast forms, and no-VLX fallbacks.
