# Research: sources/bpf-next/drivers/misc/ad525x_dpot.h

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/ad525x_dpot.h`
Purpose: shared configuration/ABI header for the AD525x family driver.
Important symbols: `DPOT_CONF()` packs features, wiper bitmap, max-position exponent, and UID into one `devid`; `DPOT_UID`, `DPOT_MAX_POS`, `DPOT_WIPERS`, `DPOT_FEAT` unpack it; `enum dpot_devid` is the device capability table.
Dependencies: only Linux scalar types plus kernel device callbacks declared through `struct ad_dpot_bus_ops` / `struct ad_dpot_bus_data`.
Integration role: defines the contract transport drivers use to call the core and the register/command constants the core interprets.
Risks: the encoded `devid` scheme is compact but opaque; mistakes in feature bits or wiper bitmaps silently misconfigure sysfs and protocol behavior.
Study notes: `max_pos` is stored as a log2 width, so the core computes `1 << DPOT_MAX_POS(devid)`; `F_SPI` is a convenience mask used to distinguish transport mode.
