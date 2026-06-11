# Research: sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip.c

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip.c`
- Purpose: platform/MMIO front-end for Lantiq/Intel xRX200/xRX300/xRX330 GSWIP switches, plus GPHY firmware loading.
- Important symbols:
  - SoC-specific phylink capability providers `gswip_xrx200_phylink_get_caps()` and `gswip_xrx300_phylink_get_caps()`.
  - `xway_gphy_match_data` tables choose FE/GE firmware names based on compatible and GSWIP version.
  - `gswip_gphy_fw_*` functions manage reset, firmware request, DMA-coherent placement, RCU register programming, and post-reset delays.
  - `gswip_probe()` maps three MMIO regions (`switch`, `mdio`, `mii`), validates hardware version against DT compatible, optionally loads GPHY firmware, then calls `gswip_probe_common()`.
- Dependencies/integration:
  - Uses `lantiq_gswip.h` register definitions, `lantiq_pce.h` microcode reference, syscon/regmap for RCU, reset/clock frameworks, DSA registration via common code.
  - HW personality is selected via `of_device_get_match_data()` returning `struct gswip_hw_info`.
- Risks:
  - Firmware load path has multiple timing assumptions (`200 ms`, `300 ms`) derived from vendor behavior; fragile on marginal systems.
  - Several writes in firmware load/remove path are unchecked or return early without undoing already-enabled resources.
  - Version/compatible validation is strict; DT mismatch causes probe refusal even if hardware is otherwise reachable.
- Study notes:
  - This file is transport/platform and GPHY-management heavy; switching behavior itself mostly lives in `lantiq_gswip_common.c`.
