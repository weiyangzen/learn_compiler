# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw88xxa.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw88xxa.h`
- Purpose: declarations and packed ABI layouts needed by `rtw88xxa.c`.
- Important symbols: packed efuse maps `rtw8821au_efuse`, `rtw8812au_efuse`, and union-bearing `rtw88xxa_efuse` with `static_assert(sizeof(...) == 512)`; `rtw_jaguar_phy_status_rpt` plus many bitfield macros for PHY parsing; exported prototypes for the shared xxA functions.
- Dependencies: `asm/byteorder.h`, `reg.h`, and opaque core types from other headers.
- Integration role: locks down efuse/PHY report memory layouts used when casting raw firmware/hardware buffers.
- Risks/study notes: correctness depends on exact packing and endianness; the `static_assert` is the critical guardrail for efuse ABI drift.
