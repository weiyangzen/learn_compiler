# Research: sources/bpf-next/lib/crc/riscv/crc-t10dif.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/riscv/crc-t10dif.h`
- Purpose: RISC-V runtime dispatch for CRC-T10DIF using Zbc carryless multiplication when available.
- Key symbols: `crc_t10dif_arch()` and dependency on `crc16_msb_clmul()` with `crc16_msb_0x8bb7_consts`. Feature check uses `riscv_has_extension_likely(RISCV_ISA_EXT_ZBC)`.
- Risks/study notes: there is no additional length threshold or SIMD gating here; the arch path is selected solely on ISA support. The backend must match the generic msb-first T10DIF convention.
