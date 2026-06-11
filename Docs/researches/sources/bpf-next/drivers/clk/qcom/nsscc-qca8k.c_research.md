# Research: sources/bpf-next/drivers/clk/qcom/nsscc-qca8k.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/nsscc-qca8k.c`
Purpose: MDIO-backed Qualcomm NSS clock-controller driver for QCA8084/QCA8K switch hardware. It exposes a very large clock/reset topology through the common QCOM CC framework, but the backing register transport is unusual: clock registers live behind Clause 22 MDIO page/register accesses rather than MMIO.

Important symbols/configuration: `QCA8K_CLK_REG_BASE` and the `convert_reg_to_mii_addr()` helpers translate logical regmap offsets into MDIO page/PHY/register triplets. The file declares many `clk_rcg2`, `clk_regmap_div`, `clk_regmap_mux`, and `clk_branch` instances for MAC0..MAC5, serdes, AHB, TLMM, MDIO, and system clocks, then publishes them via `nss_cc_qca8k_clocks[]`. Resets are enumerated in `nss_cc_qca8k_resets[]`, including single-bit and bitmask resets such as `NSS_CC_GEPHY_FULL_ARES`. `nss_cc_qca8k_regmap_config` plugs custom `reg_read`, `reg_write`, and `reg_update_bits` callbacks into regmap.

Dependencies/integration: Depends on the QCOM common clock framework (`qcom_cc_really_probe`), MDIO core (`mdio_driver`, `__mdiobus_*`), regmap, GPIO reset control, and DT bindings for clock/reset IDs. Probe first enables the reference clock and optionally toggles a `"reset"` GPIO via `nss_cc_qca8k_clock_enable_and_reset()`, then instantiates a regmap over `mdiodev->bus`.

Risks: `qca8k_mii_write()` is `void`, so `qca8k_regmap_write()` cannot propagate write failures after page selection. `qca8k_regmap_update_bits()` does `val |= value` instead of `val |= (value & mask)`, relying on callers to pass pre-masked values. MDIO bus locking is manual (`disable_locking = true`), so the correctness of `bus->mdio_lock` usage is critical. The file is highly repetitive, so index/register mismatches are an obvious maintenance hazard.

Study notes: This is a good example of adapting the generic QCOM CC model to non-MMIO transport. The interesting part is not the clock topology itself, but how regmap is repurposed over MDIO paging while still allowing standard branch/divider/RCG clock objects and QCOM reset maps to work unchanged.
