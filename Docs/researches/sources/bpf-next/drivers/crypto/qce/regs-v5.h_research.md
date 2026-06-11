# Research: sources/bpf-next/drivers/crypto/qce/regs-v5.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/regs-v5.h`
- Purpose: complete CE v5 register and bitfield definition header.
- Important symbols: MMIO offsets for version/status/config, encryption/auth segments, IV/key regions, and result fields; bit encodings for config, auth mode/size/position, encryption mode/key size, and status error conditions.
- Dependencies/integration: consumed by `common.c` for all hardware programming and status decoding.
- Risks/study notes: auth mode enums overlap numerically between SHA/HMAC and CCM/CMAC contexts, so callers must pair them with correct `AUTH_ALG`; understanding CE behavior requires this file alongside the programming sequences in `common.c`.
