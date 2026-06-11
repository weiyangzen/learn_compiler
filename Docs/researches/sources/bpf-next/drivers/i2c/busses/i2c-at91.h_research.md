# Research: sources/bpf-next/drivers/i2c/busses/i2c-at91.h

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-at91.h`
- Purpose: shared AT91 TWI ABI for the driver split. It defines register layout, bitfields, feature/capability structs, DMA state, and the main `at91_twi_dev`.
- Important symbols/config: register offsets/bits for CR/MMR/SMR/CWGR/SR/FIFO/FILTR/ACR/VER; tunables `AT91_I2C_TIMEOUT`, `AT91_I2C_DMA_THRESHOLD`, `AUTOSUSPEND_TIMEOUT`, `AT91_I2C_MAX_ALT_CMD_DATA_SIZE`; structs `at91_twi_pdata`, `at91_twi_dma`, `at91_twi_dev`.
- Dependencies/integration: consumed by core/master/slave translation units; `CONFIG_I2C_AT91_SLAVE_EXPERIMENTAL` changes both struct layout (`smr`, `slave`) and available probe/init entry points.
- Risks/study notes: `at91_twi_dev` is the cross-file contract, so fields such as `use_alt_cmd`, `recv_len_abort`, `transfer_status`, and DMA flags are statefully shared across ISR and transfer code; header-level feature flags directly gate errata handling.
