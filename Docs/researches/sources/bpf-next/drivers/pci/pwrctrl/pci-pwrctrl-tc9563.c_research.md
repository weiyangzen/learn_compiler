# Research: sources/bpf-next/drivers/pci/pwrctrl/pci-pwrctrl-tc9563.c

Source group: `group-002962-5ecf038d877d`
Grouped report: `Docs/researches/groups/group-002962-5ecf038d877d_research.md`

## `sources/bpf-next/drivers/pci/pwrctrl/pci-pwrctrl-tc9563.c`
- Purpose: hardware-specific PCI power-control driver for the TC9563 PCIe switch, using regulators, a reset GPIO, and an I2C sideband programming interface to configure the switch before PCI discovery.
- Important symbols: `struct tc9563_pwrctrl` stores supplies, per-port config, reset GPIO, I2C adapter/client; low-level helpers `tc9563_pwrctrl_i2c_read/write()` implement 24-bit BE register addresses plus 32-bit LE register values; higher-level setup includes `tc9563_pwrctrl_disable_port()`, `*_set_l0s_l1_entry_delay()`, `*_set_tx_amplitude()`, `*_set_nfts()`, and `*_disable_dfe()`. `tc9563_pwrctrl_power_on()` performs the full sequencing/programming flow.
- Configuration and policy: OF match is `"pci1179,0623"`. The driver parses an `i2c-parent` phandle plus address cell, six named regulators, `resx` GPIO, and per-port DT properties such as `aspm-l0s-entry-delay-ns`, `aspm-l1-entry-delay-ns`, `toshiba,tx-amplitude-microvolt`, `n-fts`, and `toshiba,no-dfe-support`. Unavailable child nodes cause ports to be disabled.
- Dependencies: I2C core, regulator bulk API, GPIO descriptors, OF child traversal, PCI pwrctrl core, and local PCI header helpers.
- Integration role: specialized pwrctrl provider for a switch that must be configured out-of-band before its PCIe topology can be enumerated correctly.
- Risks: the sequencing logic is register-script-heavy and hardware-specific. Error handling powers off on most failures, but there is no explicit validation of child-node count vs. `TC9563_MAX`; some helper-local arrays are block-scoped C declarations that rely on kernel toolchain support; comments note that offsets are hardcoded because register names are unknown for some power-off steps. The code also assumes no concurrent I2C access.
- Study notes: read this file as a state machine: enable rails -> hold/deassert reset through sideband GPIO registers -> apply per-port tuning/disable scripts -> final deassert. The per-port enum ordering is semantically important because DT child order is mapped directly onto DSP1/DSP2/DSP3/Ethernet.
