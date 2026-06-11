# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eeprom.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eeprom.c`
- Purpose: generic I2C EEPROM transfer helper for AMDGPU, with support for large EEPROM address encoding and page-aware writes.
- Important symbols/config: `EEPROM_PAGE_SIZE` is 256 bytes; `MAKE_I2C_ADDR()` folds high EEPROM address bits into the device address per 19-bit EEPROM wire protocol. Public entrypoints are `amdgpu_eeprom_read()` and `amdgpu_eeprom_write()`.
- Core logic: `__amdgpu_eeprom_xfer()` emits a two-message I2C transaction: write the 2-byte offset, then read or write data. Writes are split at EEPROM page boundaries and sleep 10 ms per page for write-cycle completion. `amdgpu_eeprom_xfer()` additionally respects adapter `quirks->{max_read_len,max_write_len}` by chunking transfers.
- Dependencies: Linux I2C core (`struct i2c_adapter`, `struct i2c_msg`, `i2c_transfer`), ratelimited device logging, and a helper `str_read_write(read)` from broader AMDGPU code.
- Integration role: this is the low-level EEPROM transport later reused by FRU parsing code.
- Risks/study notes: write throughput is intentionally conservative because it uses fixed `msleep(10)` rather than ACK polling. The quirk path rejects adapters whose max transfer length is too small to carry the EEPROM offset, and callers only receive byte counts or `-errno`, so partial-transfer handling matters.
