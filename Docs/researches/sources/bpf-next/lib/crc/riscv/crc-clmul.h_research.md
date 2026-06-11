# Research: sources/bpf-next/lib/crc/riscv/crc-clmul.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/riscv/crc-clmul.h`
- Purpose: common declarations for the RISC-V CLMUL-generated CRC helpers.
- Key symbols: prototypes for `crc16_msb_clmul`, `crc32_msb_clmul`, `crc32_lsb_clmul`, and 64-bit-only `crc64_msb_clmul` / `crc64_lsb_clmul`.
- Risks/study notes: this header is the contract tying together the constants header, the template-generated C translation units, and the arch dispatch headers.
