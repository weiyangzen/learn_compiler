# Research: sources/bpf-next/drivers/phy/apple/atc.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/apple/atc.c`
- Purpose: large reverse-engineered Apple Type-C combo PHY driver handling USB2, USB3, USB4/TBT, DisplayPort, a DWC3 reset controller, and Type-C switch/mux integration.
- Important symbols: `struct apple_atcphy` is the core state container with five MMIO regions, parsed firmware tunables, three PHY instances (`usb2`, `usb3`, `dp`), Type-C switch/mux objects, reset controller, mode/orientation state, and a mutex. `atcphy_modes[]` is the central policy table mapping logical modes to crossbar/lane/pipehandler behavior.
- Dependencies: generic PHY API, Type-C switch/mux/altmode APIs, DP/USB PD headers, Apple tunables (`APPLE_TUNABLE`), reset-controller framework, direct MMIO polling helpers. Compatible is `"apple,t8103-atcphy"`.
- Integration role: this is both a PHY provider and a coordination hub. Type-C orientation updates `swap_lanes`; mux state selects `APPLE_ATCPHY_MODE_*`; USB3 set_mode configures the internal pipe mux; DP `configure()` programs link-rate-specific PLL/lane settings; reset-controller hooks expose DWC3 reset through the PHY block.
- Risks: much of the register interface is undocumented and reverse engineered; many names are `UNK*`, large magic sequences exist, and USB4 pipehandler support explicitly falls back to USB2-only dummy mode. The provider returns shared PHY objects, so correctness depends on serialized external use and the internal mutex. Tuning data is mandatory for SS/DP/TBT paths; comments say USB2-only works without it.
- Study notes: key reading order is `atcphy_modes[]`, `atcphy_apply_tunables()`, pipehandler configuration, `atcphy_configure()`, then the USB3/DP-specific PHY ops. The file’s architecture is policy-table driven rather than separate drivers per protocol.
