## `sources/binutils-gdb/opcodes/i386-tbl.h` (partial chunk)

- **Purpose:** This chunk is dense, table-driven x86 opcode metadata, not executable logic. Each record appears to bind a mnemonic enum like `MN_vcompressps` or `MN_kmovd` to an opcode value, an opcode-map selector like `SPACE_0F38` / `SPACE_0F3A` / `SPACE_MAP5`, and several fixed-size metadata arrays that likely drive operand decoding, feature gating, masking/broadcast rules, tuple types, and mode restrictions.

- **Important symbols/configuration:** The visible structure is highly regular:
  - `MN_*` names enumerate instructions.
  - `SPACE_*` constants partition encoding maps.
  - The fifth field is usually `None` but sometimes a small integer or expression like `0x50|1`, which appears to encode opcode extension/sub-op selection.
  - Repeated rows for one mnemonic/opcode pair usually differ only in metadata arrays, suggesting separate forms for width, scalar/vector shape, register-vs-memory, or 32/64-bit variants.
  - Small leading numbers inside secondary arrays (`39`, `40`, `84`, `92`, `95`, etc.) look like feature-class or operand-class tags, but exact semantics are not recoverable from this chunk alone.

- **Dependencies/integration role:** This table clearly depends on enums/constants defined elsewhere (`MN_*`, `SPACE_*`, and whatever the numeric array slots mean). It is likely consumed by binutils opcode/assembler/disassembler machinery as canonical instruction-spec data. Any change here would affect binary-tooling behavior directly: accepted encodings, mnemonic lookup, operand validation, feature checks, and printed disassembly.

- **What this chunk covers:** The visible slice is heavily AVX-512-era and system-instruction focused. Families present include:
  - Compress/expand/scatter/gather and gather/scatter prefetch forms (`vcompress*`, `vpcompress*`, `vpexpand*`, `vgatherpf*`, `vscatterpf*`).
  - Unsigned/signed vector/scalar conversions (`vcvt*usi*`, `vcvt*udq*`, `vcvt*qq*`, `vcvtt*`).
  - Math-class instructions (`vfixupimm*`, `vgetmant*`, `vgetexp*`, `vrndscale*`, `vscalef*`, `vrange*`, `vreduce*`, `vrcp14*`, `vrsqrt28*`, `vexp2*`).
  - Opmask register instructions (`kadd*`, `kand*`, `kmov*`, `kshift*`, `ktest*`, `kxor*`).
  - Byte/word mask/vector conversions and comparisons (`vpcmpb/w/ub/uw`, `vpmov*b2m`, `vpmovm2*`, `vptestm*`).
  - Dot-product / AI-ish integer matrix helpers (`vpdpbusd`, `vpdpwssd`, `v4fmaddps`, `vp4dpwssd`).
  - Cache/state/system ops (`prefetchwt1`, `clflushopt`, `clwb`, `xsavec`, `xsaves`, `xrstors`, `encls/enclu/enclv`, `invlpgb`, `tlbsync`, `clzero`, `monitorx`).

- **Risks:** This is brittle data. The arrays are positional, wide, and unlabeled in the chunk, so a one-slot mistake can silently misencode instruction legality or operand semantics. Repeated nearly-identical entries make copy/paste drift likely. Bitwise opcode expressions like `0x08 | 1` or `0x50|0` also hide intent unless the generation rules are known.

- **Study notes:** Read this as a declarative ISA database, not hand-authored algorithmic code. The safest way to understand it is by grouping rows by mnemonic family and comparing the few fields that change across variants. Since this chunk starts and ends mid-structure, exact field meanings should be verified against the surrounding type definition or generator before making edits.
