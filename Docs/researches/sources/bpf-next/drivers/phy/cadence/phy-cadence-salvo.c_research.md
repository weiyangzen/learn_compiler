# Research: sources/bpf-next/drivers/phy/cadence/phy-cadence-salvo.c

Source group: `group-002974-715e234932e4`
Grouped report: `Docs/researches/groups/group-002974-715e234932e4_research.md`

## `sources/bpf-next/drivers/phy/cadence/phy-cadence-salvo.c`
- Purpose: legacy Cadence Salvo USB2/USB3 PHY driver, currently matched for NXP, using a fixed bring-up register sequence plus a few runtime mode/power controls.
- Important symbols/configuration: `struct cdns_salvo_data` supplies register stride semantics and the initialization sequence; `cdns_nxp_sequence_pair[]` is the bulk USB3 analog tuning table. USB2 behavior is adjusted through UTMI registers, including disconnect threshold selection from DT property `cdns,usb2-disconnect-threshold-microvolt`.
- Hardware flow: `.init` enables the optional PHY clock, writes every sequence pair into the USB3 register space, adjusts receiver-detect timing, sets `UTMI_REG15`, tweaks USB2 RX analog registers, programs disconnect threshold, delays 10 us, then disables the clock again.
- Dependencies: generic PHY framework, optional clock, DT match data, one MMIO resource. Mode switching relies on `set_mode` and only adds NXP-specific USB-device `B_SESSION_VALID` programming.
- Integration role: registers a single PHY provider via `of_phy_simple_xlate`; unlike the D-PHY drivers, it does not expose `configure/validate` and is effectively parameterized by DT plus built-in tables.
- Risks: much of the logic is hardcoded magic-number programming, and there is a probable read-modify-write issue in `.init`: after masking `RX_USB2_DISCONN_MASK`, `value` is replaced with `FIELD_PREP(...)`, discarding other `UTMI_AFE_RX_REG0` bits rather than preserving them.
- Study notes: treat the big sequence table as vendor tuning data, not algorithmic logic. The interesting parts are the DT disconnect-threshold mapping and the NXP-only device-mode session-valid handling.
