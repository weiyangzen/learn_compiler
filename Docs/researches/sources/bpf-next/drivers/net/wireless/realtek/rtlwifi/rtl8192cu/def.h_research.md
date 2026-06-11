# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/def.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/def.h`
- Purpose: CU-specific chip-version additions layered on top of `rtl8192ce/def.h`.
- Important symbols: `NORMAL_CHIP`, `CHIP_VENDOR_UMC`, `CHIP_VENDOR_UMC_B_CUT`, `IS_92C_1T2R()`, `IS_VENDOR_UMC()`, and bonding helpers.
- Dependencies: directly includes CE `def.h`, so CU inherits most 8192C definitions rather than redefining them.
- Integration role: provides CU-specific chip-version decoding used in `mac.c`, `hw.c`, and firmware/table selection paths.
- Risks: macro layering across CE/CU headers makes it easy to lose track of which variant owns a flag; version decoding is heavily bit-encoded and fragile to bad assumptions.
- Study notes: read this together with `rtl92c_read_chip_version()` in `mac.c` and firmware/table selection in `sw.c`/`hw.c`.
