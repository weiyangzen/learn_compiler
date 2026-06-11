# Research: sources/bpf-next/drivers/net/phy/Makefile

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/Makefile`
- Purpose: binds Kconfig symbols to concrete objects and subdirectories; `libphy-y` defines the common PHY core object set, while `obj-$(CONFIG_...)` wires optional drivers and helpers.
- Important wiring: `stubs.o` is always built when `CONFIG_PHYLIB` exists; `libphy` conditionally absorbs `swphy.o`, LED triggers, and Open Alliance helpers; directory-level builds exist for `aquantia/`, `mediatek/`, `mscc/`, `qcom/`, and `realtek/`; `nxp-c45-tja.o` is a composed object with optional MACsec companion code.
- Integration/risk notes: the Asix path is build-time swappable between C and Rust with `ifdef CONFIG_AX88796B_RUST_PHY`. This file is the authoritative map from Kconfig symbol to module/object name, so it is the first place to check when a driver is “enabled” but not linked.
