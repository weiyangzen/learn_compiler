# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/rf.h

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/rf.h`
- Purpose: minimal RF helper declarations for the 8192DE RF init/power-control path.
- Important symbols/config: prototypes for RF6052 configuration and “another PHY” enable/powerdown helpers.
- Dependencies: consumed by `phy.c` and potentially other local driver units.
- Integration role: exposes the RF-side entry points used during PHY bring-up and band switching.
- Risks: very small surface, but behavior behind these helpers is highly stateful and tied to dual-PHY coordination.
- Study notes: use this header with `rf.c` and the RF-init branches inside `phy.c`.
