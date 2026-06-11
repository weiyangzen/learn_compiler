# Research: sources/bpf-next/drivers/input/touchscreen/Kconfig

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/touchscreen/Kconfig`
- Purpose: large Kconfig menu defining touchscreen driver build options.
- Important symbols/config: top-level `INPUT_TOUCHSCREEN`; this subset visibly includes resistive, USB, serial-serio, PMIC, I2C, SPI, and SoC touchscreen options, with many secondary booleans that specialize composite drivers.
- Dependencies/integration: individual entries express bus/framework dependencies (`I2C`, `SPI_MASTER`, `MFD_*`, `OF`, `GPIOLIB`, `SERIO`, etc.), `select` helper subsystems, and document module names.
- Risks/study notes: this file is the main build/feature surface for touchscreen support; several entries are core/transport split pairs (`*_CORE` plus `*_I2C`/`*_SPI`), and multiple serial touchscreen drivers pull in `SERIO`.
