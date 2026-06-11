# Research: sources/bpf-next/lib/crc/powerpc/crc-vpmsum-template.S

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/powerpc/crc-vpmsum-template.S`
- Purpose: generic PowerPC assembly template implementing the VPMSUM-based CRC reduction pipeline; specialized by includers that define constants and `CRC_FUNCTION_NAME`.
- Key mechanics: processes aligned 16-byte multiples, reduces large buffers in 8 parallel streams to 1024 bits, then to 64 bits, then uses Barrett reduction. It conditionally byteswaps input via `BYTESWAP_DATA` and supports reflected/non-reflected CRCs with `REFLECT`.
- Risks/study notes: this is the algorithmic core for both CRC32C and CRC-T10DIF PowerPC backends, so constant tables must match the template’s polynomial/order assumptions exactly. It saves/restores many nonvolatile VMX registers, making ABI discipline critical.
