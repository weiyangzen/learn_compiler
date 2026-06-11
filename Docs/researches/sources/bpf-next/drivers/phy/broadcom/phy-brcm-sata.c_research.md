# Research: sources/bpf-next/drivers/phy/broadcom/phy-brcm-sata.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-brcm-sata.c`
- Purpose: Broadcom SATA PHY driver spanning many STB/iProc/DSL generations, with per-port PHY instances and per-family bring-up/calibration sequences.
- Important symbols: `brcm_sata_port` stores per-port DT-controlled knobs: `ssc_en`, `rxaeq_mode`, manual `rxaeq_val`, and `tx_amplitude_val`. `brcm_sata_phy_wr()`/`rd()` abstract banked PCB register access, including different per-port spacing rules. `brcm_sata_phy_init()` dispatches to family-specific init helpers.
- Dependencies: generic PHY API, child DT nodes with `reg`, and optionally named MMIO resource `"phy-ctrl"` for NS2. Compatible data selects `enum brcm_sata_phy_version`.
- Integration role: each child node becomes a PHY. Some families support post-init `calibrate()` (`STB_28NM`/`40NM`). DT properties influence SSC and RX equalization behavior before init runs.
- Risks: heavy use of undocumented magic constants and polling for PLL lock. Invalid/manual RXAEQ settings can return `-EINVAL`. Register banking behavior differs by family, so wrong compatible/resource mapping would silently program the wrong addresses.
- Study notes: useful structure is shared helpers first, then family recipes: STB SSC/RXAEQ tuning, 16nm-specific tuning, NS2/NSP/SR OOB+PLL recipes, DSL sequence. DT property handling near probe shows the externally tunable inputs.
