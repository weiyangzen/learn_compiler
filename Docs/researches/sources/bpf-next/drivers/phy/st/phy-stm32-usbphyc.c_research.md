# Research: sources/bpf-next/drivers/phy/st/phy-stm32-usbphyc.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/st/phy-stm32-usbphyc.c`
- Purpose: STM32 USB PHY controller driver exposing multiple UTMI PHY ports plus a derived 48 MHz clock output.
- Important symbols: PLL bring-up is reference-counted with `atomic_t n_pll_cons`; `stm32_usbphyc_phy_tuning()` maps many DT tuning properties into `TUNE` bits; `stm32_usbphyc_of_xlate()` also configures the UTMI switch for port 1 consumers; `stm32_usbphyc_clk48_register()` exports `ck_usbo_48m`.
- Dependencies/config: one parent clock, optional reset, two regulators `vdda1v1`/`vdda1v8`, optional per-port `vbus` regulators, child nodes with `reg` index; switch selection is encoded in phandle args for port 1.
- Integration role: both a PHY provider and clock provider for STM32MP1 USB subsystems.
- Risks/study notes: PLL consumer refcount spans PHY ports and exported clock users, which is subtle but deliberate. Child PHYs are stored by probe order while `index` comes from DT `reg`, so readers need to distinguish array position from hardware index. Resume reapplies tune registers and switch state but not full PHY init.
