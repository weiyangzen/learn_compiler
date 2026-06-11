# Research: sources/bpf-next/include/linux/mfd/mt6358/registers.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6358/registers.h`
Purpose: partial MT6358 register map focused on blocks that common MFD, RTC, IRQ, and regulator code need, rather than a full-chip dump.

Important symbols/configuration: top interrupt registers, RTC register window, per-buck `CON/DBG/ELR` offsets, per-LDO control/monitor offsets, and analog control registers. There are several alias macros that normalize special cases, such as `MT6358_BUCK_VCORE_SSHUB_*`, `MT6358_LDO_VCN33_BT_CON1`, and `MT6358_LDO_VCN33_WIFI_CON1`. The comment near the end documents MT6366 compatibility aliases that intentionally keep MT6358-style names.

Dependencies: consumed by IRQ, RTC, and regulator drivers. It pairs directly with `mt6358/core.h` for interrupt register names.

Integration role: this is the stable symbolic register namespace for MT6358-family driver code, including some cross-chip compatibility mapping.

Risks: it is not a full register map, so absence of a symbol does not mean the block does not exist. Several aliases map one symbolic name onto another register, which hides layout differences and can obscure which hardware block is really being touched.

Study notes: compared with `mt6357/registers.h`, this file is much more curated. Compared with `mt6359/registers.h`, it has fewer explicit per-field mask/shift definitions and mostly stops at register addresses.
