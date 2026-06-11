# Research: sources/bpf-next/include/linux/mfd/intel_soc_pmic_bxtwc.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/intel_soc_pmic_bxtwc.h`
Purpose: register-address catalog for the Intel Broxton Whiskey Cove PMIC. Important symbols: device I2C addresses and a set of cross-device register addresses for charger, USB ID/PHY, wake source, temperature/thermal zones, and debug BC1.2 detection. Dependencies/integration: meant to be included by BXTWC charger, USB, power, and thermal child drivers atop the Intel SoC PMIC framework. Risks/study notes: addresses are absolute composite values encoding device and register, not plain offsets, so consumers must know the access scheme used by the parent regmap. `BXTWC_USBPATH_ADDR` and `BXTWC_CHGRSTATUS_ADDR` alias the same address, emphasizing context-specific interpretation.
