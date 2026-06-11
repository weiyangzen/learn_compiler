# Research: sources/bpf-next/drivers/usb/typec/mux/nb7vpq904m.c

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/mux/nb7vpq904m.c`
- Purpose: OnSemi NB7VPQ904M Type-C redriver/retimer driver that also fronts an orientation switch and forwards downstream mux programming.
- Important symbols/configuration: `nb7vpq904m_set()` programs channel EQ/gain/loss profiles for safe, USB, DP 4-lane, and DP+USB states. `nb7vpq904m_sw_set()` forwards orientation to an underlying switch from firmware graph, then reprograms the chip. `nb7vpq904m_retimer_set()` updates this chip and then forwards the same state to an underlying mux.
- Dependencies/integration: I2C regmap, optional `enable` GPIO and `vcc` regulator, firmware-graph switch/mux discovery, `typec_retimer_register()`, and DRM AUX bridge registration. Endpoint `data-lanes` may invert lane mapping.
- Risks: removal relies on `i2c_get_clientdata(client)` but `probe()` never calls `i2c_set_clientdata()`, which is a visible lifetime bug. The driver assumes the underlying switch/mux exist and are ordered correctly in firmware.
- Study notes: this is a layered provider: it behaves as a retimer/switch externally while delegating some switching to other providers.
