# Research: sources/bpf-next/lib/crc/riscv/crc64_msb.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/riscv/crc64_msb.c`
- Purpose: template instantiation for RISC-V Zbc accelerated MSB-first CRC64, used by the ECMA flavor.
- Key symbols: `typedef u64 crc_t`, `#define LSB_CRC 0`, exported `crc64_msb_clmul()`.
- Risks/study notes: this is the natural-order counterpart to the NVMe/reflected implementation and must be paired with the ECMA polynomial constants.
