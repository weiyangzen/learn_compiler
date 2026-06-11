# Research: sources/bpf-next/lib/crc/x86/crc-pclmul-consts.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/x86/crc-pclmul-consts.h`
- Purpose: generated constant tables for x86 PCLMUL/VPCLMUL CRC implementations for CRC16 T10DIF, CRC32, CRC32C, CRC64 ECMA, and CRC64 NVMe.
- Key symbols: one packed struct per polynomial containing fold constants for multiple fold distances, shuffle tables, optional byte-swap masks, and Barrett constants.
- Risks/study notes: these tables are tightly coupled to the folding template and vector lane conventions (`HI64_TERMS`/`LO64_TERMS`). Any mismatch between constant generation and template math would silently corrupt all accelerated results.
