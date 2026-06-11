# Research: sources/bpf-next/drivers/net/dsa/sja1105/Kconfig

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/Kconfig`
- Purpose: Kconfig entry points for the NXP SJA1105/SJA1110 DSA family and optional feature subsets.
- Important symbols/configuration: `NET_DSA_SJA1105` selects core dependencies (`NET_DSA_TAG_SJA1105`, `PCS_XPCS`, `PACKING`, `CRC32`) and depends on `SPI` plus optional PTP clock support; feature toggles `NET_DSA_SJA1105_PTP`, `NET_DSA_SJA1105_TAS`, and `NET_DSA_SJA1105_VL` are layered and constrained by PTP/TAPRIO support.
- Dependencies: Kconfig dependencies encode build-time contracts with SPI transport, PTP clock infrastructure, and taprio qdisc support.
- Integration role: controls which source files in the SJA1105 directory are compiled and which capabilities appear in the driver.
- Risks: TAS and VL are only available through a strict chain of enabled features; `NET_DSA_SJA1105_TAS` has a mixed built-in/module dependency condition that matters for build combinations.
- Study notes: pair with the Makefile to see exactly which optional translation units each symbol enables.
