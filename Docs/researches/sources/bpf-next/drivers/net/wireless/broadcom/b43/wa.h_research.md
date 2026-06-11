# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/wa.h

Source group: `group-002780-2a60f5c2dfd0`
Grouped report: `Docs/researches/groups/group-002780-2a60f5c2dfd0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/wa.h`
- Purpose: tiny header exposing the workaround entry points.
- Important symbols/configuration: declares `b43_wa_initgains()` and `b43_wa_all()`.
- Dependencies/integration: included by code that triggers legacy PHY workaround programming during device/PHY initialization.
- Risks/study notes: no type-specific guards are visible here; callers must know that the implementation is effectively G-PHY-focused and warns on other PHY types.
