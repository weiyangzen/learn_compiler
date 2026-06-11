# Research: sources/bpf-next/drivers/net/ethernet/atheros/alx/hw.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/hw.c`
- Purpose: low-level ALX hardware programming layer: MDIO/PHY access, MAC/PHY/PCIe reset, ASPM tuning, link setup, and stats accumulation.
- Important symbols: `alx_wait_mdio_idle()`, PHY read/write helpers, `alx_reset_mac()`, `alx_reset_phy()`, `alx_reset_pcie()`, `alx_setup_speed_duplex()`, `alx_post_phy_link()`, `alx_configure_basic()`, `alx_update_hw_stats()`.
- Dependencies: MMIO and register constants from `hw.h`/`reg.h`, MII/MDIO helpers, PCI config APIs, and delay primitives.
- Integration role: main.c calls into this file for bring-up, resets, runtime link changes, ASPM programming, MDIO ioctl backing, and counter collection.
- Risks: `ethadv_to_hw_cfg()` maps `ADVERTISED_1000baseT_Full` to `ALX_DRV_PHY_100 | ALX_DRV_PHY_DUPLEX`, which looks suspicious and should be checked against the ALX driver-register encoding; reset and PHY-tuning behavior varies heavily by silicon revision and board quirk (`lnk_patch`), so bug reports are likely hardware-specific; stats registers appear clear-on-read, so callers must preserve locking discipline.
- Study notes: the file contains both Clause 22 and emulated Clause 45 access paths; PHY state is mirrored into driver registers (`ALX_DRV`) to detect whether firmware/driver configuration is still valid.
