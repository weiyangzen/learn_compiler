# Research: sources/bpf-next/drivers/phy/canaan/phy-k230-usb.c

Source group: `group-002975-bd814b3aed9f`
Grouped report: `Docs/researches/groups/group-002975-bd814b3aed9f_research.md`

## `sources/bpf-next/drivers/phy/canaan/phy-k230-usb.c`
Purpose: simple USB 2.0 PHY driver for Canaan K230, exposing two PHY instances backed by one HiSysConfig MMIO region.

Important symbols/configuration: `MAX_PHYS` is 2; register layout is split into per-port test/control base offsets (`K230_USB0_*`, `K230_USB1_*`). `K230_PHY_CTL0_VAL` and `K230_PHY_CTL1_VAL` are hard-coded recommended programming values built from `FIELD_PREP()` macros. `struct k230_usb_phy_global` owns the shared base; `struct k230_usb_phy_instance` stores per-port offsets and index.

Dependencies: generic PHY framework, OF phandle translation via `devm_of_phy_provider_register`, platform MMIO mapping. No clocks/resets/regmap are used.

Integration role: `probe` maps one resource, instantiates two PHYs, and serves them through `k230_usb_phy_xlate()` using phandle argument 0/1. `power_on` writes tune values and updates pull-up/pull-down bits in `TEST_CTL3`; `power_off` clears D+/D- pulldowns.

Risks: power-off does not undo the `USB_IDPULLUP0` bit set during power-on, so state is only partially reverted. No validation of phandle arg count is shown before indexing `args->args[0]`. Initialization is entirely magic-value based with no DT override knobs.

Study notes: this is a minimal shared-controller PHY provider; the key behavior difference between instance 0 and 1 is the D+/D- pulldown handling in `k230_usb_phy_power_on()`.
