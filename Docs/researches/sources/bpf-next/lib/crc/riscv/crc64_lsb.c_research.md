# Research: sources/bpf-next/lib/crc/riscv/crc64_lsb.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/riscv/crc64_lsb.c`
- Purpose: template instantiation for RISC-V Zbc accelerated LSB-first CRC64, used by the NVMe flavor.
- Key symbols: `typedef u64 crc_t`, `#define LSB_CRC 1`, exported `crc64_lsb_clmul()`.
- Risks/study notes: logic is template-derived; the important study point is that NVMe CRC64 uses reflected bit order here, matching `crc64_nvme_generic()`.
