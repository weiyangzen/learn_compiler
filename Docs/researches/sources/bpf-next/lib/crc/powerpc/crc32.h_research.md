# Research: sources/bpf-next/lib/crc/powerpc/crc32.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/powerpc/crc32.h`
- Purpose: PowerPC runtime dispatch for CRC32C using VPMSUM; CRC32 LE/BE stay generic.
- Key symbols: static key `have_vec_crypto`; worker `__crc32c_vpmsum()`; `crc32c_arch()`; init hook `crc32_mod_init_arch()`; `crc32_optimizations_arch()`.
- Risks/study notes: accelerated use requires buffer alignment correction, Altivec enablement, and explicit preempt/pagefault suppression. Optimization reporting exposes only `CRC32C_OPTIMIZATION`, reflecting the lack of PowerPC CRC32/BE fast paths in this subset.
