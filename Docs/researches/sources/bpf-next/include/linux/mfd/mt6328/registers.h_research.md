# Research: sources/bpf-next/include/linux/mfd/mt6328/registers.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6328/registers.h`
- Purpose: full MT6328 PMIC register address catalog.
- Important symbols: extensive offsets for startup/top control, clocks, reset, IRQ control/status/type, bucks (`VPROC`, `VSRAM`, `VLTE`, `VCORE1`, `VSYS22`, `VPA`), ZCD/isink, many LDOs, OTP, RTC/FGADC, audio, AUXADC buffers/thresholds, accessory detect, and charger.
- Dependencies/integration: raw-address source for regmap consumers and subsystem-specific drivers.
- Risks: file is huge and address-heavy; manual auditing is error-prone. Similar naming across analog/digital/LDO groups requires careful subsystem scoping.
- Study notes: like MT6323, the `_SET`/`_CLR` pairs and banked interrupt registers are likely central to the MFD core implementation.
