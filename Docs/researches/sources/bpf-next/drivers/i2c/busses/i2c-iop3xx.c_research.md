# Research: sources/bpf-next/drivers/i2c/busses/i2c-iop3xx.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-iop3xx.c`
- Purpose: Intel XScale IOP3xx/IXP46x controller-mode I2C driver using an interrupt-assisted but mostly synchronous algorithm layer.
- Important symbols/config: `struct i2c_algo_iop3xx_data` carries MMIO base, waitqueue, GPIO descriptors, and interrupt status latches; helpers split into reset/enable, `iop3xx_i2c_wait_*`, byte-level read/write, and message-level `iop3xx_i2c_handle_msg()` / `iop3xx_i2c_xfer()`.
- Dependencies/integration: relies on `i2c-iop3xx.h` register definitions, platform resources/IRQ, optional GPIO descriptors `"scl"`/`"sda"` for the documented GPOD quirk, and registers a numbered adapter with `I2C_CLASS_HWMON`.
- Risks/study notes: this is a byte-at-a-time driver with many 1-second waits, so throughput is limited; it explicitly refuses self-addressing (`MYSAR`) due to hardware latchup; cleanup is older/manual (`ioremap`, `request_mem_region`, raw `kfree`), so lifetime/error paths deserve close reading when modifying.
