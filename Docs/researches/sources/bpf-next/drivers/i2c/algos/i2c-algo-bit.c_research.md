# Research: sources/bpf-next/drivers/i2c/algos/i2c-algo-bit.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/algos/i2c-algo-bit.c`
Purpose: generic bit-banging master algorithm for adapters that expose SCL/SDA set/get callbacks. It implements start/restart/stop, byte TX/RX, address phases, retries, optional bus self-test, and registration helpers.

Important symbols: `struct i2c_algo_bit_data` callbacks (`setsda`, `setscl`, `getsda`, `getscl`, `pre_xfer`, `post_xfer`), exported `i2c_bit_algo`, and exported registration helpers `i2c_bit_add_bus()` / `i2c_bit_add_numbered_bus()`. Dependencies: Linux I2C core APIs, timing helpers, jiffies timeouts, and adapter-provided GPIO-like primitives. Integration role: many simple bus drivers select `I2C_ALGOBIT` and hand this file an `algo_data` block rather than implementing a hardware protocol engine themselves. Risks/study notes: arbitration loss is only noted as FIXME and not fully handled; missing `getscl` disables clock-stretch detection and attaches a quirk; `I2C_M_RECV_LEN` mutates `msg->len` in place, so callers must tolerate that.
