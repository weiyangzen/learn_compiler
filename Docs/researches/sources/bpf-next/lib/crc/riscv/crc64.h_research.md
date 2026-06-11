# Research: sources/bpf-next/lib/crc/riscv/crc64.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/riscv/crc64.h`
- Purpose: RISC-V dispatch for CRC64 ECMA and CRC64 NVMe using Zbc CLMUL helpers.
- Key symbols: `crc64_be_arch()` -> `crc64_msb_clmul()`, `crc64_nvme_arch()` -> `crc64_lsb_clmul()`, plus fallback to generic helpers.
- Risks/study notes: only 64-bit kernels get the underlying constant objects and function declarations, matching the `#ifdef CONFIG_64BIT` structure in the shared headers.
