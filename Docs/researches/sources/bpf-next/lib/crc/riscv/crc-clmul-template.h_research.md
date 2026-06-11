# Research: sources/bpf-next/lib/crc/riscv/crc-clmul-template.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/riscv/crc-clmul-template.h`
- Purpose: generic C template that generates RISC-V Zbc-optimized CRC functions for multiple widths and bit orders.
- Key symbols: helpers `clmul()`, `clmulh()`, `clmulr()`, `crc_clmul_prep()`, `crc_clmul_long()`, `crc_clmul_update_long()`, `crc_clmul_update_partial()`, and the public worker `crc_clmul()`. Template parameters are `crc_t` and `LSB_CRC`.
- Risks/study notes: this template assumes `sizeof(crc_t) <= sizeof(unsigned long)` and uses explicit alignment handling plus a 2-long folding loop. The Barrett math differs between LSB and MSB CRCs, so the constant interpretation is order-sensitive.
