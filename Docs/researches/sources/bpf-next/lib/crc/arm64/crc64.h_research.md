# Research: sources/bpf-next/lib/crc/arm64/crc64.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm64/crc64.h`
- Purpose: arm64 dispatch for CRC64 NVMe, using the NEON/PMULL backend only for large enough buffers.
- Key symbols: `crc64_nvme_arm64_c()`, `crc64_nvme_arch()`, and `#define crc64_be_arch crc64_be_generic`. Dependencies are PMULL CPU feature checks, `may_use_simd()`, and generic CRC64 helpers.
- Risks/study notes: acceleration is only attempted for `len >= 128`, and only on the `len & ~15` chunk-aligned prefix. BE CRC64 is explicitly left generic.
