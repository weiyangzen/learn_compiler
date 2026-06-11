# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-m31-eusb2.c

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-m31-eusb2.c`
- Purpose: Qualcomm M31 eUSB2 PHY driver for `qcom,sm8750-m31-eusb2-phy`; exposes one generic PHY and chains mode/init calls into a required repeater PHY.
- Important symbols: `m31_phy_tbl_entry` drives masked register programming; `m31_eusb2_priv_data` packages setup/override/reset sequences plus `fsel`; `m31eusb2_phy` holds MMIO, regulators (`vdd`, `vdda12`), clock, reset, and repeater.
- Init flow: enable regulators, init repeater, enable ref clock, pulse reset, run `setup_seq`, write `FSEL`, run override/reset tables. `m31eusb2_phy_write_readback()` verifies masked writes via readback.
- Dependencies/integration: Linux PHY, regulator, clk, reset, devicetree match data, and `devm_of_phy_get_by_index()` for the repeater relationship.
- Risks: `m31eusb2_phy_init()` ignores return values from the sequence/write helpers, so register-programming failures can be lost; both cleanup error paths return `0` instead of the original error after repeater/clock failures; sequencing relies on hard-coded magic values with no comments beyond register names.
- Study notes: compared with the older `phy-qcom-m31.c`, this version is more table-driven, adds masked readback verification, and introduces a repeater dependency plus per-SoC private data.
