# Research: sources/bpf-next/drivers/net/mdio/Kconfig

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/Kconfig`
Purpose: Build-time configuration map for MDIO core helpers, bus controllers, bridges, and MDIO mux implementations.

Important symbols/config: Enables generic helpers (`FWNODE_MDIO`, `OF_MDIO`, `ACPI_MDIO`), bus-controller drivers (`MDIO_*`), and mux frameworks (`MDIO_BUS_MUX*`). Dependency chains matter: e.g. many drivers require `OF_MDIO`, `HAS_IOMEM`, clocks, or architecture-specific symbols.

Dependencies/integration: This file controls which objects in `drivers/net/mdio/Makefile` are compiled and exposes library-style configs such as `MDIO_I2C`, `MDIO_REGMAP`, and `MDIO_CAVIUM` used by multiple drivers.

Risks/study notes: Several entries are helper-only and intentionally have no prompt text or user-facing name. Mux drivers select `MDIO_BUS_MUX`, so feature selection is layered. For repo study, use this file to map platform scope and optional subsystems before reading implementation files.
