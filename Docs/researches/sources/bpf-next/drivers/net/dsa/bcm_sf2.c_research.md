# Research: sources/bpf-next/drivers/net/dsa/bcm_sf2.c

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/bcm_sf2.c`
- Purpose: primary DSA driver for Broadcom Starfighter 2 switches, covering probe/remove, register mapping, MDIO indirection, port enable/disable, phylink callbacks, suspend/resume, WoL, IRQ handling, and per-SoC register layout selection.
- Important symbols/config:
  `bcm_sf2_sw_probe()`, `bcm_sf2_sw_setup()`, `bcm_sf2_port_setup()/bcm_sf2_port_disable()`, `bcm_sf2_imp_setup()`, `bcm_sf2_sw_mac_*()`, `bcm_sf2_mdio_register()`, `bcm_sf2_of_match`, and per-chip `bcm_sf2_*_data` tables.
  Register-selection helpers such as `bcm_sf2_reg_rgmii_cntrl()`, `bcm_sf2_reg_led_base()`, and `bcm_sf2_port_override_offset()` abstract SoC differences.
- Dependencies: tightly coupled to DSA core, phylink, phylib/MDIO, clocks/reset control, OF/device-tree parsing, and the shared Broadcom `b53` layer plus local CFP support (`bcm_sf2_cfp_*`).
- Integration role: this file is the orchestration layer; it binds platform resources, exposes `dsa_switch_ops`, delegates VLAN/FDB/EEE/bridge behavior to `b53`, and handles SF2-specific hardware sequencing around those generic helpers.
- Risks:
  unsupported port/device cases fall back to `REG_SWITCH_STATUS` after `WARN_ONCE`, which avoids crashing but can hide bad DT/port assumptions.
  `bcm_sf2_crossbar_setup()` has a `FIXME` dead branch for SERDES on BCM4908, so that mode is visibly unfinished here.
  `bcm_sf2_mdio_register()` mutates DT properties (`phandle`, `linux,phandle`) and unregisters PHY devices as a workaround, which is fragile and worth tracing carefully during MDIO/debug work.
  `bcm_sf2_sw_resume()` re-enters setup via `ds->ops->setup(ds)`, so resume correctness depends on setup being idempotent enough for already-known software state.
- Study notes: follow the lifecycle in order: `probe -> reset/crossbar/GPHY/MDIO/CFP -> b53_switch_register -> dsa ops`. For runtime behavior, port power/memory/clock handling and phylink override registers are the key SF2-specific pieces.
