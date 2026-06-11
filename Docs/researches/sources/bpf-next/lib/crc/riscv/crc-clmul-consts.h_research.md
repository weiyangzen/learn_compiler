# Research: sources/bpf-next/lib/crc/riscv/crc-clmul-consts.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/riscv/crc-clmul-consts.h`
- Purpose: shared RISC-V Zbc carryless-multiply constants for CRC16, CRC32, CRC32C, CRC64 ECMA, and CRC64 NVMe.
- Key symbols: `struct crc_clmul_consts` plus per-polynomial static constant instances, split by `CONFIG_64BIT` where needed.
- Risks/study notes: these constants are consumed by the generic CLMUL template and encode both fold-across-2-longs and Barrett-reduction parameters. Width-dependent values mean 32-bit and 64-bit kernels exercise different constant sets.
