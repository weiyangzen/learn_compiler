# Research: sources/bpf-next/lib/crc/powerpc/crc-t10dif.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/powerpc/crc-t10dif.h`
- Purpose: PowerPC glue for Altivec/VPMSUM-accelerated CRC-T10DIF.
- Key symbols: static key `have_vec_crypto`; worker `__crct10dif_vpmsum()`; `crc_t10dif_arch()`; init hook `crc_t10dif_mod_init_arch()`. It depends on Altivec enable/disable helpers, preemption/pagefault control, and CPU feature detection.
- Risks/study notes: the accelerated path requires alignment handling and only runs for sufficiently long buffers; prefixes/tails are handled by `crc_t10dif_generic()`. The code shifts the CRC into the high 16 bits before calling the asm worker and shifts it back after.
