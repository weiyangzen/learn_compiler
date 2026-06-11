# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usb43-qserdes-com-v8.h

Source group: `group-002984-cbe50afbc1c0`
Grouped report: `Docs/researches/groups/group-002984-cbe50afbc1c0_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usb43-qserdes-com-v8.h`
- Purpose: raw register-offset header for the V8 USB4.3 QSERDES COM block.
- Important symbols/configuration: a very large macro set covering SSC setup, divider/PLL programming, lock-compare thresholds, VCO tune/calibration, common clock/reset control, adaptive analog settings, LDO/DCC calibration, and status/debug registers. Mode-specific groups are repeated for mode0/mode1/mode2.
- Dependencies: compile-time only; these constants are intended for table-driven serdes programming and status inspection in drivers.
- Integration role: this is the low-level register ABI for the COM/PLL portion of the PHY. Driver tables can target a register by symbolic name without embedding magic numbers.
- Risks: the file is dense and repetitive, so copy/paste and mode-selection mistakes are the main maintenance hazard. The repeated `MODE0/MODE1/MODE2`, `EARLY`, and `ADAPTIVE` families especially need careful review when tables are added.
- Study notes: don’t read it linearly. Group symbols by function first: SSC, PLL/filter, VCO tune/calibration, common control, adaptive tuning, then status/debug.
