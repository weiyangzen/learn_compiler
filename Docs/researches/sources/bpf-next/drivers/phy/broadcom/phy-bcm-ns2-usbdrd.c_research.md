# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns2-usbdrd.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns2-usbdrd.c`
- Purpose: Northstar2 USB2 DRD PHY driver with extcon/GPIO-based cable-role detection and dynamic host/device mode switching.
- Important symbols: `ns2_phy_driver` combines several MMIO regions, GPIOs for `id`/`vbus`, IRQs, extcon, and delayed work. `extcon_work()` samples GPIO state and drives both extcon state and PHY mode transitions through `connect_change()`.
- Dependencies: generic PHY API, extcon, GPIO descriptors/IRQs, multiple named MMIO resources (`icfg`, `rst-ctrl`, `crmu-ctrl`, `usb2-strap`), polling helper for PLL lock.
- Integration role: both a PHY provider and cable-role detector. `power_on()` configures distinct host/device sequences, including PLL reset/lock, strap writes, and overcurrent polarity setup.
- Risks: state machine is implicit in GPIO combinations and delayed work; there is no explicit locking around `new_state` or register updates. Uses global `system_power_efficient_wq`. Disconnect path updates extcon but does not power down immediately.
- Study notes: the separation is `init()` sets FSM mode bits, `power_on()` performs the heavy mode-specific bring-up, and IRQ-driven work chooses `EVT_HOST` vs `EVT_DEVICE`.
