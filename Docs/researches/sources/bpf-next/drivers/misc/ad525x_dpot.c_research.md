# Research: sources/bpf-next/drivers/misc/ad525x_dpot.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/ad525x_dpot.c`
Purpose: core Analog Devices digital potentiometer driver logic plus sysfs exposure for RDAC, EEPROM, tolerance, OTP, and increment/decrement commands.
Important symbols: `struct dpot_data` caches bus ops, feature bits, RDAC mask/limits, per-wiper cache for write-only parts, and OTP enable bitmap; `dpot_read_*`/`dpot_write_*` dispatch to bus-specific handlers; `ad_dpot_probe()` derives capabilities from encoded `devid` and creates per-wiper sysfs files.
Dependencies: Linux device/sysfs/mutex APIs, delay helpers for EEPROM/OTP programming, and bus callbacks from `struct ad_dpot_bus_ops` in the header.
Integration role: shared backend used by transport-specific frontends; it abstracts SPI/I2C protocol differences and exports `ad_dpot_probe()` / `ad_dpot_remove()` for bus drivers.
Risks: many UID-specific protocol branches and bit shifts make device support fragile; most write paths ignore underlying bus return values in sysfs store paths; OTP protection is only a software gate via `otp_en_mask`; probe error unwinding removes files for all wipers, not only successfully added ones, which is safe but broad.
Study notes: feature flags drive nearly everything; special handling exists for AD5291/2/3 and AD5270/1/2/4 families; write-only SPI parts rely on `rdac_cache` and are initialized to midscale at probe.
