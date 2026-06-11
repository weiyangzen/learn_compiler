# Research: sources/bpf-next/drivers/ata/ahci_tegra.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_tegra.c`
- Purpose: NVIDIA Tegra AHCI glue with substantial controller-side bring-up: regulators, powergates, resets, auxiliary register quirks, PHY/electrical tuning, and capability backdoor programming.
- Important symbols/config: `struct tegra_ahci_soc` and `tegra_ahci_priv` encode SoC-specific supply lists, reset topology, devslp support, and register differences. `tegra_ahci_controller_init()` is the main init script. `tegra124_ahci_init()` applies fuse-derived pad calibration.
- Dependencies/integration: uses generic `ahci_platform_get_resources()`, but not generic resource enable flow directly; instead `tegra_ahci_power_on()` wraps regulator/powergate/reset plus `ahci_platform_enable_resources()`. Depends on Tegra PMC/fuse APIs and optional AUX register block.
- Risks/quirks: initialization order is strict and hardware-heavy. Backdoor programming touches class code, capability bits, and PM support flags, so mistakes can misrepresent hardware to upper layers. DevSlp support is forcibly masked on unsupported SoCs via AUX registers.
- Study notes: this is one of the deepest platform drivers here. Read it as controller firmware in C: power on, map FPCI, tune PHY/electrical/OOB, program PCI-visible identity/caps, then hand off to generic AHCI.
