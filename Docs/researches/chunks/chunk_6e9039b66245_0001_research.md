# Chunk Research: chunk_6e9039b66245_0001

Source path: `sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Line range: 1-4812

## Scope

This chunk is the opening portion of the Broadcom `brcmsmac` N-PHY implementation file. It contains the license/header, Linux and local PHY/radio includes, register access helper macros, many N-PHY calibration/control constants, several small calibration data structs, channel information record layouts, and the first group of static channel/radio parameter tables.

The chunk has no complete runtime function definitions. Its main purpose is to define the data model and lookup tables used later by N-PHY radio/channel initialization, calibration, PAPD/TSSI/RSSI work, and PHY workarounds.

## APIs and Data Definitions

- Register helper macros:
  - `READ_RADIO_REG2`, `WRITE_RADIO_REG2`, `READ_RADIO_REG3`, `WRITE_RADIO_REG3`, `READ_RADIO_REG4`, and `WRITE_RADIO_REG4` build per-core radio register IDs from token-pasted radio family/register names and `PHY_CORE_0` versus core 1 selection.
  - `WRITE_RADIO_SYN` writes a SYN-space radio register.
  - `wlc_phy_get_papd_nphy(pi)` reads PHY register `0x1e7` and masks bits 15, 14, and 13 to report PAPD-related state.

- Constants:
  - ACI/noise thresholds and channel skip/delta constants define adjacent-channel interference handling, noise entry thresholds, CRS index increments, and CRS min power table bounds.
  - RSSI calibration constants define max reads, poll count, target values for narrowband/wideband paths, sanity bounds, sign extension with `NPHY_RSSI_SXT`, and violation predicates for NB/W1/W2.
  - IQ/PAPD/TSSI/TX filter constants define gain count, PAPD table sizes, PAPD on/off values, SROM temperature shift/offset bounds, calibration temperature delta, noise variance table lengths, tone frequencies, and filter selector IDs.
  - 5357 chip-control bits `CCTRL5357_EXTPA` and `CCTRL5357_ANT_MUX_2o3` model external PA and antenna mux flags in chipcontrol register 1.

- Structs:
  - `struct nphy_iqcal_params` holds TX LPF/GM/PGA/PAD/IPA/cal gain values plus five correction words.
  - `struct nphy_txiqcal_ladder` holds percent and gain-envelope values for TX IQ calibration laddering.
  - `struct nphy_ipa_txcalgains` wraps `struct nphy_txgains` with either explicit gains or a gain table index.
  - `struct nphy_papd_restore_state` snapshots per-core feedback mixer, VGA, internal PA, AFE control/override, power-up, attenuation, and `mm` state for PAPD restore.
  - `struct nphy_ipa_txrxgain` describes RX calibration gain programming and a TX power index.
  - `struct chan_info_nphy_2055`, `struct chan_info_nphy_radio205x`, `struct chan_info_nphy_radio2057`, `struct chan_info_nphy_radio2057_rev5`, and `struct nphy_sfo_cfg` define channel table record formats for radio PLL/SYN, logen, RX/TX tune, and PHY bandwidth values.

- Static tables:
  - IPA RX calibration gain tables are provided for 5 GHz and 2 GHz, with rev7 variants: `nphy_ipa_rxcal_gaintbl_5GHz`, `nphy_ipa_rxcal_gaintbl_2GHz`, `nphy_ipa_rxcal_gaintbl_5GHz_rev7`, and `nphy_ipa_rxcal_gaintbl_2GHz_rev7`.
  - `NPHY_IPA_REV4_txdigi_filtcoeffs` stores 7 rows of 15 TX digital filter coefficients.
  - Channel tables in this chunk include complete definitions for `chan_info_nphy_2055`, `chan_info_nphyrev3_2056`, `chan_info_nphyrev4_2056_A1`, `chan_info_nphyrev5_2056v5`, `chan_info_nphyrev6_2056v6`, `chan_info_nphyrev5n6_2056v7`, and `chan_info_nphyrev6_2056v8`.
  - `chan_info_nphyrev6_2056v11` starts at line 4675 and is only partially covered by this chunk.

## Control Flow

There is no executable C control flow in lines 1-4812. The visible control logic is macro expansion and compile-time data selection encoded for later consumers.

The radio register macros branch on `core == PHY_CORE_0` inside expression macros to choose core-0 or core-1 register namespaces. The RSSI violation macros implement threshold checks as boolean expressions. The table data itself encodes channel-specific choices that later functions use rather than computing PLL/logen/TX/RX/PHY bandwidth settings dynamically.

Later in the same source file, channel setup code selects among these static channel tables based on N-PHY revision and radio revision, then scans for a matching `chan` entry and applies its register fields. That use site is outside this chunk.

## State and Data Model

The chunk models hardware state rather than mutable software-owned state:

- Radio register identity is represented by token-pasted constants from radio family, register space, core, and register name.
- Calibration state includes RSSI target/sanity thresholds, RX IQ calibration gain stepping states, PAPD restore snapshots, TX digital filter coefficients, and IPA RX calibration gain rows.
- Channel state is represented by dense per-channel records. Each record begins with channel number and frequency, followed by radio-family-specific programming values and six PHY bandwidth fields.
- The channel tables cover 5 GHz channels such as 184-228 and 32-182 plus 2.4 GHz channels 1-14. The exact register values vary by radio revision table.

Most arrays are `static const`, making them internal to this translation unit and immutable. A few fields and constants use plain integer literals whose semantic names are only recoverable from the struct member order.

## Dependencies

- Linux headers provide basic kernel types and helpers: `linux/kernel.h`, `linux/delay.h`, and `linux/cordic.h`.
- Local Broadcom/mac80211 driver headers provide hardware IDs, chipcommon/PMU/D11 definitions, PHY shim/public/private types, radio accessors, register constants, PHY tables, and SoC helpers.
- Macros and table layouts depend on external definitions including `read_radio_reg`, `write_radio_reg`, `read_phy_reg`, `PHY_CORE_0`, `NREV_GE`, `struct brcms_phy`, `struct nphy_txgains`, and radio/register constants from `phyreg_n.h`, `phytbl_n.h`, and `phy_radio.h`.
- The static channel tables are consumed later by channel lookup and channel programming functions in this same file, especially the code around channel table selection and 2055/2056 channel setup outside this chunk.

## Risks

- The channel tables are large positional initializers. Any struct field reorder, omitted literal, or copied row error would silently program wrong PLL/logen/RX/TX/PHY bandwidth registers.
- The chunk boundary cuts through `chan_info_nphyrev6_2056v11`; analyzing or moving only this range as a standalone C fragment would produce incomplete data and invalid syntax.
- The register helper macros rely on token pasting and unparenthesized `pi` use in the called accessors. They are convenient but brittle if called with unexpected tokens or expressions with side effects.
- Several constants are hardware-tuned magic values. Changing thresholds, PAPD masks, filter coefficients, or channel rows without hardware validation can degrade radio sensitivity, calibration stability, power control, or regulatory channel behavior.
- The `unknown` member in `struct chan_info_nphy_2055` shows that at least one field lacks an explicit semantic name in this source, increasing risk for future maintenance or table generation.

## Unresolved Cross-Chunk References

- `chan_info_nphyrev6_2056v11` starts in this chunk at line 4675 but continues past line 4812; its remaining channel rows and closing initializer are outside this chunk.
- `struct chan_info_nphy_radio2057`, `struct chan_info_nphy_radio2057_rev5`, and `struct nphy_sfo_cfg` are defined here, but their large 2057/SFO table users appear after this chunk.
- Runtime consumers of the tables and macros, including channel table selection, radio programming, calibration routines, and workarounds, are outside this chunk.
- The actual definitions for radio register constants, PHY register constants, `struct brcms_phy`, `struct nphy_txgains`, and low-level register access functions are in included headers or other source chunks.
