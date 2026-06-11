# Research: sources/bpf-next/drivers/i2c/busses/i2c-powermac.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-powermac.c`
- Purpose: Apple PowerMac bus adapter that bridges Linux I2C/SMBus requests onto the `pmac_low_i2c` firmware/controller API and manually instantiates child devices from Apple device tree data.
- Important symbols/config: `i2c_powermac_smbus_xfer()` translates SMBus sizes into `pmac_i2c_setmode()` plus `pmac_i2c_xfer()` calls; `i2c_powermac_xfer()` only supports single-message plain I2C; custom helpers parse odd DT properties (`reg`, `i2c-address`, fallback names like `cereal`/`deq`) and synthesize `MAC,*` modaliases to avoid matching generic drivers.
- Dependencies/integration/risks: depends on `<asm/pmac_low_i2c.h>` bus objects supplied as platform data and on OF helpers for manual child registration; notable quirks are intentional deviation from normal SMBus block-read semantics, hardcoded Apple workarounds for missing codecs/devices, and `max_num_msgs = 1`, so repeated-start multi-message generic I2C is intentionally unsupported here.
