# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/nvm.c

Source group: `group-002482-1b4fd8351a3d`
Grouped report: `Docs/researches/groups/group-002482-1b4fd8351a3d_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/nvm.c`
- Purpose: EEPROM/NVM access helpers for the driver, including low-level clocked serial access, EERD polling, SPI write support, checksum validation/update, PBA string extraction, MAC address readback, and NVM reload.
- Important symbols/configuration:
  - Bit-banged helpers: `e1000_raise_eec_clk`, `e1000_lower_eec_clk`, `e1000_shift_out_eec_bits`, `e1000_shift_in_eec_bits`.
  - Arbitration/polling: `e1000e_acquire_nvm`, `e1000e_release_nvm`, `e1000e_poll_eerd_eewr_done`, `e1000_ready_nvm_eeprom`.
  - Read/write entry points: `e1000e_read_nvm_eerd`, `e1000e_write_nvm_spi`.
  - Validation/identity: `e1000_read_pba_string_generic`, `e1000_read_mac_addr_generic`, `e1000e_validate_nvm_checksum_generic`, `e1000e_update_nvm_checksum_generic`, `e1000e_reload_nvm_generic`.
- Dependencies:
  - Uses MMIO register helpers/macros from `e1000.h` (`er32`, `ew32`, `EECD`, `EERD`, `EEWR`, `RAL/RAH`, NVM constants).
  - Relies on `hw->nvm` metadata (`type`, `delay_usec`, `opcode_bits`, `address_bits`, `page_size`, `word_size`) and `nvm->ops.acquire/release`.
- Integration role:
  - Provides generic backends plugged into `hw->nvm.ops`; callers in probe/reset/EEPROM tooling use these to validate checksum, fetch MAC/PBA, and persist changes.
  - `read_mac_addr_generic` actually sources MAC from RAR0 MMIO, not directly from EEPROM contents.
- Risks:
  - Access is timing-sensitive; failures are timeout-based and depend on microsecond delays and correct grant sequencing.
  - SPI writes are page-oriented and byte-swapped per 16-bit word before shifting out.
  - `e1000_read_pba_string_generic` has two encodings: legacy packed hex and pointer-to-string; buffer sizing must match the selected format.
  - Checksum validation has a special TGP exception for `NVM_CHECKSUM_UNINITIALIZED`.
- Study notes:
  - Follow the stack from public entrypoints down to `EECD` bit toggling to understand the hardware protocol.
  - Distinguish register-based reads (`EERD`) from manual SPI transactions; the file supports both.
