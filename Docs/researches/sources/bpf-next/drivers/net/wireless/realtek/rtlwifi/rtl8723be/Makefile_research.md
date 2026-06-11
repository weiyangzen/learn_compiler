# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/Makefile

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/Makefile`
- Purpose: Kbuild fragment for the `rtl8723be` PCI driver.
- Important symbols: `rtl8723be-objs` aggregates `dm.o fw.o hw.o led.o phy.o pwrseq.o rf.o sw.o table.o trx.o`; `obj-$(CONFIG_RTL8723BE) += rtl8723be.o`.
- Dependencies: standard kernel Kbuild naming convention; object list shows the driver is split into DM, firmware, hardware init, PHY/RF, power sequencing, tables, software glue, and TX/RX code.
- Integration role: enables the whole driver only when `CONFIG_RTL8723BE` is set.
- Study notes: this manifest is useful for mapping control flow across modules; `trx.o`, `rf.o`, `sw.o`, and `table.o` are referenced but not included in the prompt.
