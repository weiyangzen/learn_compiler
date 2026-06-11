# Research: sources/bpf-next/drivers/i2c/busses/i2c-cbus-gpio.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-cbus-gpio.c`
- Purpose: GPIO bit-banged CBUS adapter for Nokia tablets, exposing only SMBus word read/write over a proprietary 3-bit-address/5-bit-register serial format.
- Important symbols/config: `cbus_send_bit/data()`, `cbus_receive_bit/word()`, `cbus_transfer()`, constants `CBUS_ADDR_BITS=3`, `CBUS_REG_BITS=5`, three GPIOs `clk/dat/sel`.
- Dependencies/integration: uses three unnamed GPIO descriptors from the platform device and exports a numbered `i2c_adapter` whose algorithm only implements `smbus_xfer`/`smbus_xfer_atomic`.
- Risks/study notes: transfer is protected with `spin_lock_irqsave()` and directly flips GPIO directions/values, so latency assumptions are tight; only `I2C_SMBUS_WORD_DATA` is accepted, everything else is `-EINVAL`; end-of-transfer sequencing is fully custom, not standard I2C.
