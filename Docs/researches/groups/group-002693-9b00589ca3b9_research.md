## `sources/bpf-next/drivers/net/phy/bcm-phy-ptp.c`
- Purpose: Broadcom PHY PTP support layer for BCM54210E-class hardware. It exposes a `struct mii_timestamper` for MAC/PHY timestamping and a `struct ptp_clock_info` PHC for time read/set/adjust, external timestamp, and 1PPS/perout.
- Important symbols/config: `struct bcm_ptp_private` is the core state holder. Register blocks are split across expansion registers for slice control, timestamp capture, NCO time/frequency, sync in/out, heartbeat capture, and interrupt/status. `bcm_ptp_clock_info` wires Linux PTP callbacks to hardware operations.
- Dependencies: heavy use of `bcm_phy_read_exp()/write_exp()` from `bcm-phy-lib.h`; PTP core (`ptp_clock_register`, `ptp_schedule_worker`, `ptp_clock_event`); packet classification helpers (`ptp_parse_header`, `ptp_get_msgtype`); PHY `mii_timestamper` hooks.
- Integration role: `bcm_ptp_probe()` is called from the generic Broadcom PHY driver and only accepts `PHY_ID_BCM54210E`. `bcm_ptp_config_init()` initializes the PHY’s network sync engine; `bcm_ptp_stop()` is used during suspend/shutdown paths.
- Risks: timestamp matching for TX is best-effort by `seq_id` and `msgtype`, with queue timeout/expiration logic that can drop stale SKBs. RX one-step mode strips inserted timestamps from packet data in-place. Several operations rely on polling `INTR_STATUS` without sleep; failures return timeout rather than retrying longer.
- Study notes: the framesync path is central. Time read/set/adjtime all route through `bcm_ptp_framesync_ts()` / `bcm_ptp_settime_locked()`, meaning the PHY’s frame-sync capture semantics are the real timebase boundary.

## `sources/bpf-next/drivers/net/phy/bcm54140.c`
- Purpose: PHY driver for the quad-port BCM54140, including per-port link/interrupt handling, package-wide register access, downshift/EDPD tunables, and optional hwmon telemetry.
- Important symbols/config: `struct bcm54140_priv` stores port index and base package address. `bcm54140_get_base_addr_and_port()` discovers the 4-PHY package layout by scanning adjacent MDIO addresses. `bcm54140_b0_workaround()` applies a PLL restart erratum for revision B0.
- Dependencies: `bcm_phy_{read,write,modify}_rdb()` for per-port RDB access; `__phy_package_*` helpers for global/package registers; hwmon core under `CONFIG_HWMON`; generic phylib suspend/resume/tunable/cable-test helpers.
- Integration role: registers one `phy_driver` for `PHY_ID_BCM54140`; uses `devm_phy_package_join()` so multiple port instances share the package identity. Global top interrupt mask programming is coordinated through base-port access.
- Risks: base-address detection assumes identical PHY IDs occupy 4 consecutive addresses; mixed topologies or unexpected bus layouts fail with `-EINVAL`. Hwmon alarm bits are latched in software and cleared on read, so consumer polling behavior matters.
- Study notes: this file is split cleanly between per-port PHY behavior and package-global concerns. The hwmon conversions normalize raw ADC fields into milli-Celsius and millivolts using datasheet-derived formulas embedded as macros.

## `sources/bpf-next/drivers/net/phy/bcm63xx.c`
- Purpose: minimal driver for Broadcom 63xx integrated PHYs, mainly interrupt setup and a small config quirk around pause capability.
- Important symbols/config: `MII_BCM63XX_IR` is both interrupt control/status. `bcm63xx_config_init()` globally masks interrupts, then unmasks duplex/speed/link events and forcibly sets pause support because ASYM_PAUSE is read-only per datasheet.
- Dependencies: generic phylib plus `bcm_phy_ack_intr()` / `bcm_phy_handle_interrupt()` from `bcm-phy-lib.h`.
- Integration role: exposes two `phy_driver` entries for the same hardware with different OUIs. Marked `PHY_IS_INTERNAL`.
- Risks: no custom status/config-aneg path, so correctness depends on generic phylib behavior fitting these internal PHYs. The pause-bit override is policy baked into init.
- Study notes: very small driver; useful as a reference for how Broadcom internal PHYs often reuse common interrupt helpers while only customizing register masks.

## `sources/bpf-next/drivers/net/phy/bcm7xxx.c`
- Purpose: large Broadcom internal PHY family driver covering multiple process generations (40nm/28nm/16nm), EPHY/GPHY variants, AFE tuning, EEE/APD/downshift, custom MMD emulation for limited hardware, and stats retention across suspend.
- Important symbols/config: `struct bcm7xxx_phy_priv` holds stats shadow storage. The major init paths are `bcm7xxx_28nm_config_init()`, `bcm7xxx_28nm_ephy_config_init()`, `bcm7xxx_16nm_ephy_config_init()`, and older `bcm7xxx_config_init()`. Macros `BCM7XXX_28NM_GPHY/EPHY`, `BCM7XXX_40NM_EPHY`, `BCM7XXX_16NM_EPHY` generate driver table entries.
- Dependencies: many `bcm-phy-lib.h` helpers for AFE/MISC/shadow/register tuning, EEE, APD, downshift, jumbo enable, and stats export. Uses generic phylib AN/status/suspend, optional clock enablement via `devm_clk_get_optional_enabled()`.
- Integration role: central driver for many SoC-integrated Broadcom PHY IDs. It extends phylib with custom `.read_mmd/.write_mmd` on 28nm EPHYs because those parts lack real Clause 45 support but expose shadowed equivalents.
- Risks: highly revision-specific magic values dominate the AFE paths. Wrong revision/patch decoding or reusing sequences on nearby silicon would be risky. Several init flows intentionally perform dummy reads after reset to work around MDIO bring-up issues; missing that ordering would break access.
- Study notes: read this as a collection of hardware recipes keyed by silicon revision, not as a uniform driver. The suspend path preserves stats shadow before generic suspend, which matters if later analysis depends on ethtool counters surviving low power transitions.

## `sources/bpf-next/drivers/net/phy/bcm84881.c`
- Purpose: Clause 45 driver for BCM84881/84891/84892 NBASE-T PHYs, especially SFP+-module usage where host-side interface changes with negotiated copper speed.
- Important symbols/config: `bcm84881_wait_init()` blocks AN programming until PMA reset clears. `bcm84881_fill_possible_interfaces()` and `bcm8489x_config_init()` constrain valid host interfaces. `bcm8489x_led_*` functions implement hardware LED offload for BCM84891/92.
- Dependencies: generic Clause 45 phylib (`genphy_c45_*`), LED trigger infrastructure, MMD PMA/AN/VEND1 register access.
- Integration role: `config_init` validates interface mode up front; `read_status` resolves copper AN state, then for BCM84881 derives the MAC-facing interface and speed from vendor register `0x4011`. BCM84891/92 additionally allow USXGMII-only operation and LED offload.
- Risks: autonegotiation-disable is explicitly rejected or forced-link-down because the PHY behavior was observed to be broken. Interface-switch logic in `read_status()` mutates `phydev->interface` dynamically, which upstream consumers must tolerate.
- Study notes: useful distinction between BCM84881 and BCM8489x variants: 84881 changes host interface with speed, while USXGMII-capable 84891/92 keep a fixed host interface and rely on USXGMII symbol replication semantics.

## `sources/bpf-next/drivers/net/phy/bcm87xx.c`
- Purpose: simple Clause 45 10G Broadcom PHY driver for BCM8706/8727, with optional device-tree register initialization.
- Important symbols/config: `bcm87xx_of_reg_init()` parses `broadcom,c45-reg-init` tuples of `<devid reg mask value>` and applies them at init. `bcm87xx_read_status()` determines link by checking PMD signal detect, PCS status, and PHYXS lane status.
- Dependencies: OF support under `CONFIG_OF_MDIO`, MMD read/write helpers, generic phylib interrupt machine trigger.
- Integration role: `match_phy_device()` matches against `phydev->c45_ids.device_ids[4]` instead of standard Clause 22 ID matching, reflecting Clause 45 packaging. `config_aneg()` is unsupported and returns `-EINVAL`.
- Risks: status handling hardcodes a 10G-only link model and sets `speed=10000`, `duplex=1` when all sub-blocks are good; no broader mode negotiation is represented. DT register override is powerful but easy to misconfigure.
- Study notes: this is effectively a fixed-function 10G PHY driver with a DT-based escape hatch for board-specific tuning.

## `sources/bpf-next/drivers/net/phy/broadcom.c`
- Purpose: the main Broadcom PHY driver for many BCM54xx/BCM52xx/BCMAC families. It covers init sequences, interrupt setup, RGMII delays, SerDes mode switching, BroadR-Reach support, WoL, suspend/resume, per-PHY stats, LED defaults, and optional BCM PTP attachment.
- Important symbols/config: `struct bcm54xx_phy_priv` holds stats, optional `bcm_ptp_private`, wake IRQ state, and BroadR-Reach mode. Core paths are `bcm54xx_config_init()`, `bcm54xx_suspend()/resume()`, `bcm54xx_phydsp_config()`, and the BroadR-Reach-specific `bcm5481x_*` / `bcm54811_*` routines. `bcm54xx_phy_probe()` allocates state, stats, PTP support, and optional wake GPIO IRQ.
- Dependencies: extensive reliance on `bcm-phy-lib.h`; integrates directly with `bcm-phy-ptp.c` via `bcm_ptp_probe/config_init/stop`. Uses OF properties (`brr-mode`, `enet-phy-lane-swap`), GPIO/IRQ wakeup, generic phylib C37/C22 helpers, and WoL helpers from the Broadcom library.
- Integration role: this is the umbrella driver table for a large set of Broadcom PHY IDs. It centralizes shared behaviors while dispatching model-specific init/config-aneg/read-status quirks. PTP is only attached when `bcm_ptp_probe()` accepts the model.
- Risks: many code paths depend on `phydev->dev_flags` and DT properties to select power, clock, wake, and interface behavior; board description errors can silently misprogram the PHY. BroadR-Reach mode changes both ability discovery and AN/status semantics, so users of `phydev->supported`/`advertising` need the mode correct early.
- Study notes: the file’s structure is layered: common BCM54xx init, model-specific patches, then specialized subfamilies (BroadR-Reach, fiber/SerDes, FET). The PTP hooks are intentionally thin wrappers around the separate PTP file.

## `sources/bpf-next/drivers/net/phy/cicada.c`
- Purpose: basic driver for Cicada/Vitesse CIS8201/CIS8204 gigabit PHYs with init and interrupt support.
- Important symbols/config: `cis820x_config_init()` writes default values to auxiliary and extended control registers; `cis820x_config_intr()` toggles the interrupt mask register; `cis820x_handle_interrupt()` checks the status register and triggers phylib state handling.
- Dependencies: plain phylib register reads/writes, no vendor helper library.
- Integration role: registers two driver entries differentiated by PHY ID/mask, both sharing the same simple logic.
- Risks: almost no PHY-specific read-status or AN customization, so behavior is mostly delegated to generic phylib. The module description has a typo (“Cicadia”), but that is cosmetic.
- Study notes: very old-style driver with many legacy includes; most of them are unused in the visible code and reflect historical kernel patterns rather than current functional dependencies.

## `sources/bpf-next/drivers/net/phy/cortina.c`
- Purpose: tiny Clause 45 driver for the Cortina CS4340 10G EDC/CDR PHY.
- Important symbols/config: `cortina_probe()` reads chip ID LSB/MSB through device 0 registers and verifies it matches the bound driver. `cortina_read_status()` treats GPIO interrupt-status bit `0x8` as link-up and hardcodes 10G full duplex.
- Dependencies: Clause 45 MDIO access through `mdiobus_c45_read()`, generic `gen10g_config_aneg`.
- Integration role: essentially a binding guard plus a non-generic link-status implementation for a narrow PHY type.
- Risks: status inference is extremely device-specific and only considers one GPIO interrupt bit. No interrupt, power, or advanced mode handling is present.
- Study notes: the driver trusts DT/MDIO discovery enough to bind first, then double-checks chip ID manually before proceeding.

## `sources/bpf-next/drivers/net/phy/davicom.c`
- Purpose: Davicom DM9161/DM9131 10/100 PHY driver with interface-mode init, interrupt handling, and a custom AN/isolation sequence.
- Important symbols/config: `dm9161_config_init()` isolates the PHY, programs MII vs RMII in `MII_DM9161_SCR`, clears 10BT config, then reenables autoneg. `dm9161_config_intr()` uses `MII_DM9161_INTR` mask bits; `dm9161_handle_interrupt()` filters on change bits.
- Dependencies: plain phylib, no vendor helper layer.
- Integration role: supports several DM9161 revisions plus DM9131. Only DM9161 variants get the special `config_init/config_aneg`; DM9131 only wires interrupt support.
- Risks: both init and AN config isolate the PHY first; if upper layers assume uninterrupted connectivity during reconfiguration, link flaps are inherent. RMII/MII selection is strict and returns `-EINVAL` for anything else.
- Study notes: another legacy driver with broad header includes. The actual logic is compact and focused on a few vendor registers.

## `sources/bpf-next/drivers/net/phy/dp83640.c`
- Purpose: full-featured PHY timestamping/PTP driver for the National Semiconductor DP83640. It provides a shared PHC per MDIO bus, PHY status-frame parsing for RX/TX/event timestamps, external timestamp inputs, periodic outputs, calibration across multiple PHYs, and `mii_timestamper` packet timestamping.
- Important symbols/config: `struct dp83640_private` owns per-PHY timestamp queues/pools and MAC-facing timestamper hooks; `struct dp83640_clock` owns shared PHC state and extended-register paging/locking. Core flows are `ptp_dp83640_*` methods, `decode_status_frame()`, `dp83640_rxtstamp()/txtstamp()`, and `recalibrate()`.
- Dependencies: `dp83640_reg.h` register/bit definitions; phylib; PTP core; packet parsing/classification; multicast address management for proprietary status frames; MDIO page/broadcast access.
- Integration role: only one PHC is registered per MII bus, with one “chosen” PHY and optional sibling PHYs in `phylist`. The driver enables proprietary status frames so timestamps are delivered as Ethernet packets and matched back to SKBs or exposed as PHC events.
- Risks: this is concurrency-heavy code with multiple locks (`extreg_lock`, `clock_lock`, `rx_lock`, skb queue locks) and timeout-based matching. Calibration and broadcast writes affect all PHYs on the bus package and depend on correct pin assignment/module parameters. Proprietary status-frame parsing assumes precise wire format and endianness handling.
- Study notes: key architectural point is that timestamps do not come from normal per-packet metadata registers alone; they arrive through PHY-generated status frames which the RX hook intercepts and decodes.

## `sources/bpf-next/drivers/net/phy/dp83640_reg.h`
- Purpose: generated register/bitfield header for DP83640 PTP/status-frame hardware.
- Important symbols/config: page numbers (`PAGE4/5/6`), PTP control/status/data registers, status-frame config registers, trigger/event config, rate adjustment, clock source, and rich bit definitions such as `PTP_ENABLE`, `TRIG_*`, `EVNT_*`, `PSF_*`, `TX_TS_EN`, `RX_TS_EN`.
- Dependencies: consumed directly by `dp83640.c`; no standalone logic.
- Integration role: centralizes register ABI for the driver’s paged extended-register accesses and the encoding/decoding of timestamp/event control words.
- Risks: generated headers encode hardware ABI; any mismatch with silicon revision would corrupt nearly every control path. A few comments reflect uncertainty (`PTP_RXTS` “in six? 16-bit reads”), which signals areas to verify against datasheet if behavior is suspect.
- Study notes: reading this header alongside `dp83640.c` is necessary to understand the bit-packing in trigger/event/timestamp operations.

## `sources/bpf-next/drivers/net/phy/dp83822.c`
- Purpose: unified TI driver for DP83822/25/26 10/100 PHYs with support for copper/fiber mode, WoL, RMII/RGMII configuration, per-board analog tuning, LED offload, and interrupt handling.
- Important symbols/config: `struct dp83822_private` caches fiber/WoL/LED/GPIO/analog-tuning state. `dp83822_config_init()` handles clock output, analog drive/termination, LED muxing, RGMII delays, fiber mode, and WoL restore. `dp83826_config_init()` adds RMII mode and DAC amplitude programming; `dp83822_attach_mdi_port()` infers or declares medium type.
- Dependencies: generic phylib plus MMD vendor-register access, OF/device properties, `phy_port` medium description, ethtool WoL and LED trigger APIs.
- Integration role: wraps several related PHY IDs via macros `DP83822_PHY_DRIVER`, `DP83825_PHY_DRIVER`, `DP83826_PHY_DRIVER`. Probe functions mostly populate per-device policy from DT/firmware properties before shared init applies it.
- Risks: many board-specific properties can conflict (`gpio2` as clock vs LED, RMII-only GPIO3 LED use, invalid amplitude/termination values). Fiber mode disables autoneg and rewrites supported/advertised linkmodes, so incorrect strap/property interpretation materially changes link model.
- Study notes: visible code shows a strong split between silicon capability and board policy. Much of the driver’s complexity is in translating DT/firmware configuration into vendor register fields rather than link management itself.

## `sources/bpf-next/drivers/net/phy/dp83848.c`
- Purpose: TI/NS DP83848/DP83620/TLK10X 10/100 PHY driver with standard suspend/resume and custom interrupt support.
- Important symbols/config: `dp83848_config_intr()` programs `DP83848_MICR` and `DP83848_MISR`; `dp83848_handle_interrupt()` filters on enabled link/speed/duplex/AN bits. `dp83848_config_init()` handles the DP83620 quirk where BMSR falsely reports AN capability, so BMCR is used to infer `phydev->autoneg`.
- Dependencies: generic phylib only.
- Integration role: one macro-generated table covers four closely related PHY IDs, differing only by name and optional `config_init`.
- Risks: interrupt logic depends on correct MISR semantics where lower bits are enables and upper bits are status. Only DP83620 gets the autoneg quirk fix; other variants assume generic phylib interpretation is correct.
- Study notes: compact modernized driver; useful contrast with `dp83822.c` because it stays close to generic phylib and exposes far fewer board-policy knobs.
