# Research: sources/bpf-next/lib/crc/powerpc/crct10dif-vpmsum_asm.S

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/powerpc/crct10dif-vpmsum_asm.S`
- Purpose: PowerPC CRC-T10DIF specialization of the VPMSUM template, with non-reflected constants and generated function `__crct10dif_vpmsum`.
- Key symbols: `.constants`, `.short_constants`, `.barrett_constants`, `#define CRC_FUNCTION_NAME __crct10dif_vpmsum`.
- Risks/study notes: unlike the CRC32C specialization, this one omits `REFLECT`, so byte/order assumptions differ materially. The surrounding C glue also shifts the CRC into/out of the upper bits, so the asm contract is narrower than a plain `u16` API.
