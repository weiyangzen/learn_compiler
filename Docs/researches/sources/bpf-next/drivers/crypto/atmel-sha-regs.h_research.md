# Research: sources/bpf-next/drivers/crypto/atmel-sha-regs.h

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-sha-regs.h`
- Purpose: register-definition header for the Atmel SHA engine, including digest/data windows, control/mode/status registers, PDC DMA registers, version register, and shared flag aliases for algorithm/HMAC selection.
- Important symbols/configuration: `SHA_MR_ALGO_*`, `SHA_MR_HMAC`, `SHA_MR_UIHV/UIEHV`, interrupt bits, and `SHA_FLAGS_*` aliases reused as software mode encodings by `atmel-sha.c` and authenc integration.
- Dependencies: `GENMASK` for field masks.
- Integration role: hardware ABI for the Atmel SHA driver and the internal AES-authenc bridge.
- Risks: software reuses hardware-mode bits as internal flags, which is efficient but makes correctness sensitive to bit allocation.
- Study notes: the presence of both `UIHV` and `UIEHV` hooks explains how newer revisions can restore intermediate hash state and support hardware HMAC initialization.
