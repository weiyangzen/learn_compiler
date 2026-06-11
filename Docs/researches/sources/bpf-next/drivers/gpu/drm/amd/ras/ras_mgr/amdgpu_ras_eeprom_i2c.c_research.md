# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_eeprom_i2c.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_eeprom_i2c.c`
Purpose: EEPROM backend for RAS bad-page data over I2C.

Important symbols/configuration:
- `ras_eeprom_i2c_config()` derives the EEPROM base address from Atom firmware if available, otherwise hardcodes certain MP1 IP versions to `0x40000`.
- `ras_eeprom_i2c_xfer()` performs paged EEPROM reads/writes using `i2c_transfer()`, handling address bytes, page-boundary-limited writes, and 10 ms write-cycle sleeps.
- `amdgpu_ras_eeprom_i2c_sys_func` exports function pointers to rascore.

Dependencies:
- Uses Atom firmware query `amdgpu_atomfirmware_ras_rom_addr`, IP-version matching, Linux I2C APIs, and rascore’s `ras_eeprom_sys_func`.

Integration role:
- Supplies persistent storage transport for rascore EEPROM logic.

Risks:
- Write path uses fixed `msleep(10)` instead of ACK polling, so performance is conservative.
- Address normalization from VBIOS assumes the documented 8-bit wire-format semantics.
- Transfer return is partial-byte count on short success-like behavior, so callers must handle nonnegative partials carefully.

Study notes:
- The comments clearly document the 19-bit EEPROM address model and why `MAKE_I2C_ADDR` uses top address bits.
