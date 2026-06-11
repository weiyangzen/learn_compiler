# Research: sources/bpf-next/drivers/mux/Kconfig

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/mux/Kconfig`
- **Purpose:** Declares the generic multiplexer subsystem (`MULTIPLEXER`, `MUX_CORE`) and four concrete drivers: I2C `MUX_ADG792A`, SPI `MUX_ADGS1408`, GPIO `MUX_GPIO`, and regmap/MMIO `MUX_MMIO`.
- **Important configuration:** `MUX_CORE` selects `MULTIPLEXER`; driver entries are `tristate` and gated by bus/framework dependencies (`I2C`, `SPI`, `GPIOLIB || COMPILE_TEST`, `OF`, `REGMAP_MMIO`).
- **Dependencies/integration:** This is the build-time entry point for the mux subsystem; other code relies on these symbols to include core and driver objects.
- **Risks:** `MULTIPLEXER` is a hidden bool, so build enablement flows indirectly through `MUX_CORE` and driver symbols; `MUX_MMIO` requires DT/OF-backed configuration and regmap MMIO support.
- **Study notes:** `#mux-control-cells` and `idle-state` mentioned in drivers are not documented here, so DT bindings must be learned from code or external binding docs not present in this subset.
