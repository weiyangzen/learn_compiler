# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/sec.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sec.h`
- Purpose: security register/mask definitions and public CAM API.
- Important symbols: register addresses `RTW_SEC_CMD_REG`, `WRITE_REG`, `READ_REG`, `CONFIG`; control bits for write enable, polling, default-key use, TX/RX decrypt, and engine enable.
- Dependencies: core security structures from unseen headers and the generic register access layer.
- Integration role: shared constants used by `sec.c` and callers enabling security.
- Risks/study notes: CAM entry shift and default-key count are hardware policy assumptions; callers must align with them.
