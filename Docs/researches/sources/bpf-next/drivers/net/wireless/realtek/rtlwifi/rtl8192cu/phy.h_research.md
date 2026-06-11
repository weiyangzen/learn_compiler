# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/phy.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/phy.h`
- Purpose: CU PHY declarations layered atop CE PHY definitions.
- Important symbols: prototypes for BB block enable, config loaders, RF register access, LC calibration, bandwidth callback, and RF power-state changes.
- Dependencies: includes `../rtl8192ce/phy.h`.
- Integration role: CU-facing PHY interface used by `hw.c`, `rf.c`, and HAL registration.
- Risks: reused CE include means constants and helper contracts are inherited rather than localized.
- Study notes: pair with `phy.c` and `table.h`.
