# Research: sources/bpf-next/drivers/regulator/rt6245-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rt6245-regulator.c`
- Purpose: unusual one-wire/byte-coded Richtek regulator driver that uses a synthetic regmap over SMBus write-byte commands plus optional enable GPIO.
- Important symbols/configuration: virtual registers (`RT6245_VIRT_*`) model OCP, OTP, PG delay, slew, switch frequency, and VOUT; `rt6245_reg_write()` converts a `(reg,val)` pair into a single encoded byte with parity-like checksum bit. Descriptor exposes linear voltage selection and ramp-delay selection through virtual regmap state.
- Dependencies/integration: regmap is write-only in practice via custom `reg_write`, backed by flat cache and register defaults; DT properties such as `"richtek,oc-level-select"` and `"richtek,switch-freq-select"` are written once at probe.
- Risks: there is no explicit hardware readback path, so regcache is the source of truth after initialization. The encoding protocol in `rt6245_reg_write()` is device-specific and easy to break if register numbering or checksum rules are misunderstood.
- Study notes: enable/disable rely entirely on GPIO plus regcache sync; without the GPIO, `disable()` is unsupported.
