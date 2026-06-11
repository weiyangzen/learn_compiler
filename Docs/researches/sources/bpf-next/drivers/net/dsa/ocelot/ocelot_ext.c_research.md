# Research: sources/bpf-next/drivers/net/dsa/ocelot/ocelot_ext.c

Source group: `group-002373-61ecee5b3fed`
Grouped report: `Docs/researches/groups/group-002373-61ecee5b3fed_research.md`

## `sources/bpf-next/drivers/net/dsa/ocelot/ocelot_ext.c`
- Purpose: thin platform-driver wrapper for externally controlled Ocelot VSC7512-class switches using the shared Felix library.
- Important symbols/configuration:
  - `vsc7512_port_modes` declares per-port supported PHY modes.
  - `ocelot_ext_ops` reuses generic Ocelot reset/watermark helpers and Felix netdev/port adapters.
  - `vsc7512_info` supplies `felix_register_switch()` with regmaps/regfields/VCAP data from `vsc7514_regs.h`, plus serdes/phylink callbacks.
- Dependencies:
  - Linux platform driver framework, `linux/mfd/ocelot.h`, regmap, shared Ocelot core, and Felix library.
  - Hardware tables come from `soc/mscc/vsc7514_regs.h`, not from this file.
- Integration role:
  - `ocelot_ext_probe()` registers the switch with `switch_base=0`, one flooding PGID, no PTP, no MAC Merge, and initial protocol `DSA_TAG_PROTO_OCELOT`.
  - Remove/shutdown just delegate to DSA unregister/shutdown and clear drvdata.
- Risks:
  - This file is deliberately thin, so most behavior is inherited from `felix.c` plus the unseen `vsc7514_*` tables; visible local risk is low.
  - Because resources are obtained through the MFD/regmap path rather than explicit local resource tables, correctness depends on parent-device setup.
- Study notes:
  - This is the minimal example of how the Felix library is reused: almost no switch logic lives here beyond selecting chip descriptors.
