# Research: sources/bpf-next/drivers/i2c/i2c-stub.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-stub.c`
- Purpose: virtual SMBus/I2C chip emulator used for testing client drivers against a synthetic adapter and synthetic devices.
- Important symbols: module params `chip_addr[]`, `functionality`, banking params `bank_reg[]`/`bank_mask[]`/`bank_start[]`/`bank_end[]`; transfer engine `stub_xfer()`; global adapter `stub_adapter`.
- Configuration/data flow: up to 10 chips are created; each chip tracks a byte pointer, 256 word registers, optional banked register storage, and optional SMBus block payloads remembered per command.
- Dependencies: only the SMBus adapter interface; the stub exposes an adapter via `i2c_add_adapter()` and handles transactions internally without backing hardware.
- Integration role: good for regression and functional testing of SMBus client behavior, especially block commands and banked register maps.
- Risks: only the functionality bits selected by the module parameter are advertised; semantics are intentionally simplified and may not match hardware edge cases; bank masks assume contiguous bits.
- Study notes: `stub_xfer()` is effectively a compact reference model for how common SMBus operations mutate device state.
