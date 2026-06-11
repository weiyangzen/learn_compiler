# Research: sources/bpf-next/drivers/net/pcs/pcs-rzn1-miic.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pcs/pcs-rzn1-miic.c`
**Purpose:** Renesas MII-converter PCS driver/library for RZ/N1 and RZ/T2H-class SoCs. **Important symbols/config:** two large `modctrl_match` tables map DT-described muxing to hardware `MIIC_MODCTRL`; `miic_config()` programs per-port converter mode/speed; `miic_parse_dt()` interprets child nodes, port mappings, and PHY_LINK polarity; platform probe initializes resets, runtime PM, register access style, hardware mode, and stores drvdata for later `miic_create()`. **Dependencies/integration:** mixes phylink PCS instances (`miic_port`) with a shared platform device (`miic`), DT bindings, reset controls, runtime PM, and raw MMIO. **Risks/study notes:** DT-to-hardware matching is strict and errors out with a config dump; register write unlocking differs by SoC; `miic_create()` depends on the platform driver having fully probed and set drvdata.
