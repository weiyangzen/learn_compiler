# Research: sources/bpf-next/lib/crc/s390/crc32.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/s390/crc32.h`
- Purpose: s390 dispatch layer that chooses between generic CRC routines and Vector Extension Facility (VX) workers.
- Key symbols: `DEFINE_CRC32_VX` macro, instantiated as `crc32_le_arch`, `crc32_be_arch`, `crc32c_arch`; `crc32_optimizations_arch()`. Dependencies include `cpu_has_vx()`, `kernel_fpu_begin/end`, and stack VX state storage.
- Risks/study notes: acceleration requires at least `VX_MIN_LEN + VX_ALIGN_MASK` and uses explicit prealignment to 16 bytes. All three variants share the same wrapper pattern, reducing duplication but coupling behavior tightly.
