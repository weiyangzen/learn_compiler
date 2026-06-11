# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_nvm.c

Source group: `group-002517-784e8a5412df`
Grouped report: `Docs/researches/groups/group-002517-784e8a5412df_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_nvm.c`

- Purpose: low-level NVM/EEPROM helpers for reading via hardware registers, deriving MAC address, and validating/updating the NVM checksum.
- Important symbols:
  - `igc_poll_eerd_eewr_done`: polls `IGC_EERD` or `IGC_EEWR` until `IGC_NVM_RW_REG_DONE`.
  - `igc_read_nvm_eerd`: bounded read path using the EERD register interface.
  - `igc_read_mac_addr`: reconstructs MAC address from RAR0 (`IGC_RAL(0)`, `IGC_RAH(0)`), not directly from EEPROM contents.
  - `igc_validate_nvm_checksum` and `igc_update_nvm_checksum`: checksum over words `0..NVM_CHECKSUM_REG`.
- Dependencies:
  - Internal hardware abstractions from `igc_mac.h` / `igc_nvm.h`.
  - Register I/O macros `rd32`/`wr32`.
  - Function-pointer based NVM backend through `hw->nvm.ops.read` and `hw->nvm.ops.write`.
- Integration role:
  - `igc_probe` in `igc_main.c` calls into NVM validation logic before accepting the device.
  - MAC initialization in probe can fall back to `hw->mac.ops.read_mac_addr`, which this file implements.
- Risks:
  - Polling is synchronous and busy-wait based (`100000` attempts with `udelay(5)`), so failures can be slow and CPU-expensive.
  - Bounds checking in `igc_read_nvm_eerd` is correct but strict; callers must already know word-based offsets and sizes.
  - Checksum logic assumes the device-specific checksum contract `NVM_SUM`; that convention is hardware-coupled.
- Study notes:
  - This file is intentionally small and register-centric.
  - The split between “read MAC from RAR” and “validate/update EEPROM checksum via NVM ops” is worth noting: not all MAC-related reads go through the same path.
