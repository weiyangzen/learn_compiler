## `sources/binutils-gdb/opcodes/i386-tbl.h`

This chunk is a dense declarative slice of the i386 opcode table covering mostly AVX/VEX-encoded floating-point compare, conversion, extraction/insertion, masked move, and data-movement instructions. It is table data, not executable logic: each row binds a mnemonic like `MN_vcmpneqps`, `MN_vcvtpd2ps`, or `MN_vmovaps` to an opcode byte, opcode space (`SPACE_0F`, `SPACE_0F38`, `SPACE_0F3A`), an extension/immediate selector, and several opaque fixed-width metadata arrays.

Important visible symbol families:
- Compare aliases centered on opcode `0xc2`: `MN_vcmp*ps/pd/ss/sd` variants, including ordered/unordered, quiet/signaling, true/false, and scalar/packed forms.
- Generic compare forms: `MN_vcmpps`, `MN_vcmppd`, `MN_vcmpss`, `MN_vcmpsd` also use `0xc2` but have operand count `4` and `None` in the extension slot, implying a generic form parameterized by an immediate predicate instead of a fixed alias.
- Conversion families: `MN_vcvtdq2pd`, `MN_vcvtdq2ps`, `MN_vcvtpd2dq`, `MN_vcvtpd2ps`, `MN_vcvtps2dq`, `MN_vcvtps2pd`, `MN_vcvtss2si`, `MN_vcvtsd2si`, `MN_vcvtsi2ss`, `MN_vcvtsi2sd`, `MN_vcvtt*`.
- Data movement / shuffle-ish families: `MN_vmovaps`, `MN_vmovapd`, `MN_vmovd`, `MN_vmovddup`, `MN_vmovdqa`, `MN_vmovdqu`, `MN_vmovhlps`, `MN_vmovhps`, `MN_vmovhpd`, `MN_vextractf128`, `MN_vextractps`, `MN_vinsertf128`, `MN_vinsertps`, `MN_vmaskmov*`, `MN_vlddqu`, `MN_vldmxcsr`, `MN_vdppd`, `MN_vdpps`, `MN_vhadd*`, `MN_vhsub*`.

Visible configuration patterns:
- `SPACE_0F`, `SPACE_0F38`, and `SPACE_0F3A` partition encoding maps.
- The fifth field varies between fixed small integers like `0x04`, `0x1f`, literal digits like `2`, and `None`; in this chunk it strongly acts as an opcode extension, sub-op selector, or immediate-predicate discriminator.
- Packed/scalar and single/double precision variants are represented as separate rows rather than derived programmatically.
- Many mnemonics appear twice or more with the same opcode and mnemonic but different metadata arrays, showing multiple encoding forms or operand-routing variants under one assembler spelling.

Dependencies and integration role:
- This file is clearly consumed by assembler/disassembler opcode machinery elsewhere in binutils/gdb.
- The `MN_*` symbols, `SPACE_*` constants, and the struct layout for these initializer rows are external dependencies not shown here.
- The compact trailing arrays appear to encode operand kinds, feature gating, and/or encoding legality. Their exact schema is not visible here, but they are the real integration surface: downstream code will interpret them to parse, validate, print, and encode instructions.

Risks visible in this chunk:
- High duplication: compare aliases alone span many nearly identical rows, so maintenance mistakes can easily desynchronize mnemonic, predicate selector, operand count, or metadata bits.
- Opaque positional arrays are hard to audit manually; a one-bit error would be difficult to spot in review.
- Alias/generic consistency matters: specialized `vcmp*` rows must stay aligned with the generic `vcmpp*` immediate form or assembler/disassembler behavior can diverge.
- Similar instruction families (`pd` vs `ps`, `ss` vs `sd`, ordered vs unordered, quiet vs signaling) are visually easy to confuse.

Study notes:
- Treat this chunk as generated-schema-like data, not hand-written algorithmic code.
- The most useful way to read it is by grouping rows by opcode family:
  - `0xc2` compare family
  - `0x5a/0x5b/e6/2a/2c/2d/2f` conversion/compare scalar family
  - `0x28/0x6f/0x7e/d6/12/16/17` move/extract/insert family
  - `0x40/0x41` dot-product family
- The presence of both fixed-predicate aliases and generic `vcmpp*` forms is the key structural fact in this chunk.
- Any deeper interpretation of the numeric arrays needs the struct definition and enum tables from other parts of the source file or generator pipeline.
