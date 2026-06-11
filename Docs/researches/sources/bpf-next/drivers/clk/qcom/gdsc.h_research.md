# Research: sources/bpf-next/drivers/clk/qcom/gdsc.h

Source group: `group-001155-b6b2cbabf478`
Grouped report: `Docs/researches/groups/group-001155-b6b2cbabf478_research.md`

## `sources/bpf-next/drivers/clk/qcom/gdsc.h`
Purpose: shared definition of Qualcomm GDSC descriptors and public registration helpers.

Important symbols/configuration: `struct gdsc` embeds `generic_pm_domain` and the register metadata needed by `gdsc.c`: control/status offsets, optional alternate collapse control, hardware-trigger register, clamp-I/O control, retention control register list (`cxcs`), transition wait values, allowable power states (`PWRSTS_OFF`, `PWRSTS_RET`, `PWRSTS_ON` and combinations), reset metadata, and optional regulator supply. Flags such as `VOTABLE`, `CLAMP_IO`, `HW_CTRL`, `SW_RESET`, `POLL_CFG_GDSCR`, `ALWAYS_ON`, `RETAIN_FF_ENABLE`, and `HW_CTRL_TRIGGER` define sequencing features. `struct gdsc_desc` is the bulk-registration container. Prototypes expose `gdsc_register()`, `gdsc_unregister()`, and `gdsc_gx_do_nothing_enable()` behind `CONFIG_QCOM_GDSC`.

Dependencies: generic PM domains, regmap/regulator/reset-controller forward declarations, kernel config guard.

Integration role: this header is the ABI between SoC-specific clock drivers that declare power domains and the generic GDSC implementation that registers/manages them.

Risks: many behavior switches are bitflag-driven, so incorrect flag combinations in SoC tables can silently change power sequencing. Several members are raw register offsets or pointer lists with little type-level protection.

Study notes: when reading a clock controller driver, every `struct gdsc` literal should be mapped back to these fields to understand what `gdsc.c` will actually do.
