# Research: sources/bpf-next/drivers/crypto/caam/desc.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/desc.h`
- Purpose: master constant catalog for CAAM descriptor encoding: command opcodes, bit fields, protocol identifiers, RNG/AEAD/hash modes, move/math/jump semantics, protocol PCL values, and FIFO/NFIFO formats.
- Important symbols/configuration: defines the binary ABI for descriptor words, including `CMD_*`, `HDR_*`, `OP_ALG_*`, `FIFOST_TYPE_RNGSTORE`, `OP_PCLID_RSA*`, TLS/IPsec protocol IDs, and many field masks/shifts. `MAX_CAAM_DESCSIZE` and `KEK_BLOCKSIZE` are key sizing anchors.
- Dependencies: none internally; consumed by descriptor constructors and any code that manually reasons about job/shared descriptor contents.
- Integration role: foundational ABI header for the whole driver family. Files like `desc_constr.h`, `ctrl.c`, `caamprng.c`, `pkc_desc.c`, and `key_gen.c` build descriptors by composing these constants.
- Risks: this file is effectively hardware ABI. Any wrong constant or mismatched shift/mask corrupts descriptor semantics. It is also dense and long, so local mistakes are hard to audit without hardware manuals.
- Study notes: treat it as a reference table, not a narrative source file. For behavior, pair it with actual constructor usage in `desc_constr.h` and the descriptor-emitting `.c` files.
