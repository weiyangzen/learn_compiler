# Research: sources/bpf-next/lib/crc/crc64-main.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/crc64-main.c`
- Purpose: generic CRC64 core for ECMA-182 (`crc64_be`) and NVMe (`crc64_nvme`), with optional arch override include and module init hook.
- Key symbols: `crc64_be_generic()`, `crc64_nvme_generic()`, `crc64_be()`, `crc64_nvme()`. It includes generated `crc64table.h` and optionally `$(SRCARCH)/crc64.h`.
- Risks/study notes: `crc64_nvme()` intentionally inverts CRC before and after calling the backend, so optimized backends must implement the uninverted inner update convention. BE and NVMe paths use different bit orders and different generated tables.
