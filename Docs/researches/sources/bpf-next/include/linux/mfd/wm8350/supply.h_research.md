# Research: sources/bpf-next/include/linux/mfd/wm8350/supply.h

Source group: `group-003783-1e546778dc47`
Grouped report: `Docs/researches/groups/group-003783-1e546778dc47_research.md`

## `sources/bpf-next/include/linux/mfd/wm8350/supply.h`
Purpose: private WM8350 PMIC power/charger header exposing charger register addresses, bitfields, IRQ indices, policy encoding helpers, and lightweight driver state structs for the power-supply subdriver.

Important symbols/configuration: `WM8350_BATTERY_CHARGER_CONTROL_{1,2,3}`, charger-state bits like `WM8350_CHG_ENA_R168`, masks such as `WM8350_CHG_EOC_SEL_MASK`, policy encoders like `WM8350_CHG_FAST_LIMIT_mA(x)` and `WM8350_CHG_EOC_mA(x)`, supply voltage readback registers, and IRQ IDs for charger and external source events. `struct wm8350_charger_policy` is the key machine-data contract; `struct wm8350_power` binds platform device and three `power_supply` instances (`battery`, `usb`, `ac`).

Dependencies: Linux power-supply core, mutex header, and `platform_device`/PMIC code via referenced structs.

Integration role: this header is the register/ABI vocabulary used by the WM8350 charger/power driver and board code that supplies charging policy values.

Risks: helper macros do only bit packing, not range validation; invalid mA/mV inputs can silently truncate. IRQ numbers are local indices, so misuse outside the matching IRQ domain would be easy. `rev_g_coeff` is opaque here, so driver readers need source to understand calibration behavior.

Study notes: map policy fields directly to charger control registers, especially `eoc_mA`, `fast_limit_mA`, and trickle settings; the naming shows a split between wall/USB charge throttling and battery-condition monitors.
