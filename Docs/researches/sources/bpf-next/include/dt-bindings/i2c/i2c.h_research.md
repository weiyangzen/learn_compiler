# Research: sources/bpf-next/include/dt-bindings/i2c/i2c.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/i2c/i2c.h`
Purpose: I2C address-property flags; symbols: `I2C_TEN_BIT_ADDRESS` and `I2C_OWN_SLAVE_ADDRESS` in the top bits; deps: none; role: DT flags attached to I2C addresses/specifiers; risk/study note: these are flag bits layered onto address values, so consumers must mask carefully.
