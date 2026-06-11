## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.c`
- Purpose: fixed-point helper layer for PHY code. It implements saturating 16/32-bit add/sub/shift, Q-format multiply, sign-bit normalization, and a table/interpolation based `qm_log10()`.
- Important symbols: `qm_mulu16()` returns the high 16 bits of a 16x16 unsigned product; `qm_muls16()` is a signed Q15-style multiply with a special `0x8000 * 0x8000` saturation case; `qm_add16()/qm_add32()` and `qm_sub16()` saturate; `qm_shl16()/qm_shl32()` emulate saturating left shift by repeated doubling; `qm_norm32()` counts redundant sign bits; `qm_log10()` uses `log_table[]`, `LOG_TABLE_SIZE`, `LOG2_LOG_TABLE_SIZE`, `Q_LOG_TABLE`, and `LOG10_2`.
- Dependencies: only includes [`phy_qmath.h`](sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.h), and relies on kernel-style integer typedefs (`u16`, `s16`, `s32`, `u32`).
- Integration role: this is reusable math infrastructure for PHY calibration/estimation code that must avoid floating point and preserve hardware-oriented Q-format behavior.
- Risks: `qm_log10()` visibly assumes a positive, normalized-or-near-normalized input but does not reject `N <= 0`; the comment admits accuracy depends on normalization. Right shifts of signed values are also relied on for arithmetic behavior. Saturating shifts via repeated addition are simple but potentially slow in hot paths.
- Study notes: read `qm_log10()` as “normalize -> table lookup on leading bits -> interpolate with next 16 bits -> adjust exponent/Q-format -> convert log2 to log10”.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.h`
- Purpose: public interface for the PHY fixed-point math helpers implemented in `phy_qmath.c`.
- Important symbols: prototypes for `qm_mulu16`, `qm_muls16`, `qm_add32`, `qm_add16`, `qm_sub16`, `qm_shl32`, `qm_shl16`, `qm_shr16`, `qm_norm32`, and `qm_log10`.
- Dependencies: includes `<types.h>` for the fixed-width typedefs and uses a normal include guard `_BRCM_QMATH_H_`.
- Integration role: this is the narrow ABI surface for math utilities used elsewhere in the PHY subtree; the function signatures encode the intended Q-format and saturation behavior.
- Risks: no semantic annotations in the interface beyond names, so callers must already know the Q-format contract, especially for `qm_muls16()` and `qm_log10()`.
- Study notes: treat this header as the contract layer; most of the behavioral detail lives in the `.c` comments.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_radio.h`
- Purpose: register map and bitfield catalog for multiple Broadcom radio blocks used by `brcmsmac` PHY code.
- Important symbols/configuration: common control bits (`RXC0_*`, `TXC0_*`, `TXC1_*`), read offsets (`RADIO_2055_READ_OFF`, `RADIO_2057_READ_OFF`, `RADIO_2064_READ_OFF`), core selectors (`RADIO_MIMO_CORESEL_*`), then very large register-address namespaces for radio revisions/families 2055, 2064, 2056, and 2057 plus mask/shift macros such as `RADIO_2055_RRCAL_START`, `RADIO_2056_VCM_MASK`, and `RADIO_2057_VCM_MASK`.
- Dependencies: none beyond normal preprocessing; this is a pure constant header.
- Integration role: low-level PHY/radio code can use symbolic names instead of raw addresses when programming RF/analog hardware registers, calibration state, gain stages, RSSI routing, PA/TSSI paths, PLL/VCO blocks, and per-core configuration.
- Risks: this file is effectively ABI data. Any wrong constant, duplicated value, or revision mix-up can silently misprogram hardware. The sheer volume of macros also makes manual review and maintenance error-prone.
- Study notes: the visible organization is by radio family/revision, then by functional block. For code reading, first identify the target radio revision, then stay within that macro namespace.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phyreg_n.h`
- Purpose: N-PHY register/table ID and bitfield definitions for MIMO PHY control code.
- Important symbols/configuration: table IDs (`NPHY_TBL_ID_*`), RF-sequencer trigger/status bits (`NPHY_RfseqTrigger_*`, `NPHY_RfseqStatus_*`), RF-sequencer command enums for generic and rev3 hardware (`NPHY_RFSEQ_CMD_*`, `NPHY_REV3_RFSEQ_CMD_*`), classifier/IQ-flip/sample bits, power-control init constants, RSSI source selectors, rev7 gain-code masks, and helper macros `NPHY_IqestIqAccLo/Hi`, `NPHY_IqestipwrAccLo/Hi`, `NPHY_IqestqpwrAccLo/Hi`.
- Dependencies: none visible beyond macro expansion.
- Integration role: this header supplies the symbolic IDs used when loading PHY tables and manipulating N-PHY control registers across revisions.
- Risks: many constants are revision-specific and numerically dense; using a rev3 command on later hardware, or the wrong table ID, would be easy to do and hard to detect from the type system.
- Study notes: separate the file mentally into three groups: table IDs, RF-sequence control, and revision-specific masks/helpers.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.c`
- Purpose: static table payloads for LCN PHY initialization/calibration, exported through `struct phytbl_info` descriptors and TX gain tables.
- Important symbols/configuration: many revision/band-specific arrays such as `dot11lcn_gain_tbl_rev0`, `dot11lcn_*_2G`, `dot11lcn_*_5G`, ext-LNA variants, and control tables (`min_sig_sq`, `noise_scale`, `fltr_ctrl`, `ps_ctrl`, `sw_ctrl`, `nf_table`, `spur_tbl`, `unsup_mcs_tbl`, `iq_local_tbl`, `papd_compdelta_tbl`). Exported descriptor sets include `dot11lcnphytbl_info_rev0`, `dot11lcnphytbl_rx_gain_info_*`, and several `dot11lcn_sw_ctrl_tbl_info_*` objects. TX power path data is exposed as `dot11lcnphy_2GHz_gaintable_rev0`, `dot11lcnphy_2GHz_extPA_gaintable_rev0`, and `dot11lcnphy_5GHz_gaintable_rev0`.
- Dependencies: includes `<types.h>` and [`phytbl_lcn.h`](sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.h); uses `ARRAY_SIZE` and `struct phytbl_info` from included headers.
- Integration role: this file is the data source for table-loading code. Each `phytbl_info` entry couples a data pointer with table ID, offset, and element width so a loader can push the right blob into PHY table memory.
- Risks: metadata/data mismatches would be catastrophic for hardware bring-up. The visible subset also shows an interface mismatch: the header declares `dot11lcn_sw_ctrl_tbl_info_4313_epa_combo`, but this `.c` defines `dot11lcn_sw_ctrl_tbl_info_4313_bt_epa` and not the declared `_epa_combo` symbol.
- Study notes: the key abstraction is not the raw arrays but the `struct phytbl_info` wrappers. Read the arrays only after locating which descriptor a caller selects for a chip revision/band/external-LNA combination.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.h`
- Purpose: declarations for the LCN PHY table bundles and TX gain-table record format.
- Important symbols: externs for `dot11lcnphytbl_info_rev0`, `dot11lcnphytbl_rx_gain_info_*`, switch-control table descriptors, and `dot11lcnphy_*gaintable_rev0`; `struct lcnphy_tx_gain_tbl_entry` defines the visible per-entry fields `gm`, `pga`, `pad`, `dac`, `bb_mult`.
- Dependencies: includes `<types.h>` and `phy_int.h` for `struct phytbl_info`.
- Integration role: consumers can select prebuilt LCN table sets and TX gain entries without knowing the static-array names in the `.c`.
- Risks: there is no include guard in the visible header. Also, the declared `dot11lcn_sw_ctrl_tbl_info_4313_epa_combo` does not have a matching definition in the provided `.c`, which is a concrete linkage risk within this subset.
- Study notes: this header is small but important because it defines the shape of TX gain entries and names the exported table bundles that other PHY code will request.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.c`
- Purpose: large static table repository for N/MIMO PHY revisions 0, 3, 7, and 16.
- Important symbols/configuration: rev0 exports `mimophytbl_info_rev0` and `mimophytbl_info_rev0_volatile` built from tables like `frame_struct_rev0`, `frame_lut_rev0`, `tmap_tbl_rev0`, `tdtrn_tbl_rev0`, `pilot_tbl_rev0`, TDI tables per antenna and bandwidth, `noise_var_tbl*`, `mcs_tbl_rev0`, and per-core LUTs for gain/power/IQ/LOFT. Rev3 adds revision-specific `ant_swctrl_tbl_rev3*`, `frame_struct_rev3`, `noise_var_tbl_rev3`, rev3 LUTs, and separate volatile descriptor sets. Rev7 reuses much of rev3 but swaps in `tmap_tbl_rev7`, `noise_var_tbl_rev7`, and adds PAPD tables (`papd_comp_rfpwr_tbl_*`, `papd_comp_epsilon_tbl_*`, `papd_cal_scalars_tbl_*`). Rev16 exposes a reduced subset centered on noise/power/gain/IQ/LOFT LUTs.
- Dependencies: includes `<linux/kernel.h>`, `<types.h>`, and [`phytbl_n.h`](sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.h); uses `ARRAY_SIZE` and `struct phytbl_info`.
- Integration role: like the LCN table file, this is table payload plus metadata for a loader. The table IDs and offsets line up with the N-PHY constants from `phyreg_n.h`, enabling revision-specific PHY programming during initialization/calibration.
- Risks: the file is almost entirely magic-number data, so correctness depends on exact preservation of values, widths, offsets, and revision routing. There is visible data duplication across revisions, which raises maintenance drift risk. No validation or test scaffolding is visible here.
- Study notes: focus on the exported descriptor arrays first (`mimophytbl_info_rev0/rev3/rev7/rev16` and volatile variants). The static arrays underneath are best understood by category: framing/mapping, channel estimation/training, per-core gain and power LUTs, then PAPD support for later revisions.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.h`
- Purpose: declaration header for the MIMO/N-PHY table bundles defined in `phytbl_n.c`.
- Important symbols: `ANT_SWCTRL_TBL_REV3_IDX`, externs for all `mimophytbl_info_rev*` descriptor arrays and their size constants, plus exported `noise_var_tbl_rev3` and `noise_var_tbl_rev7`.
- Dependencies: includes `<types.h>` and `phy_int.h`.
- Integration role: provides the named entry points for revision-specific PHY table loading logic elsewhere in the driver.
- Risks: no include guard is visible. Because the public surface is large and revisioned, any missing or inconsistent extern would become a link-time or runtime selection issue.
- Study notes: the naming scheme is systematic: `rev0`, `rev3`, `rev7`, `rev16`, with `volatile` variants for tables that are likely rewritten more dynamically.
