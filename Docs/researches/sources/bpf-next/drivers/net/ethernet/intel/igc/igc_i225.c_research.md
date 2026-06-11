# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_i225.c

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_i225.c`
- Purpose: i225/i226-family specific NVM, semaphore, EEE, flash, and LTR handling.
- Important symbols/configuration: semaphore paths (`igc_get_hw_semaphore_i225`, `igc_acquire_swfw_sync_i225`, `igc_release_swfw_sync_i225`), NVM read/write/update/validate implementations, flash presence detection, `igc_set_eee_i225()`, and `igc_set_ltr_i225()`.
- Dependencies: uses `igc_hw` op tables, generic helpers such as `igc_read_nvm_eerd`, `igc_validate_nvm_checksum`, `igc_put_hw_semaphore`, speed/duplex MAC ops, and many `IGC_*` register constants from `igc_defines.h`.
- Integration role: this file plugs family-specific methods into `hw->nvm.ops` and provides power/performance policy hooks used after link changes and EEE configuration.
- Risks/study notes: both `igc_read_nvm_srrd_i225()` and `igc_write_nvm_srwr_i225()` loop in chunks but pass `offset` instead of `offset + i` to the underlying read/write helper, which would duplicate/overwrite the first chunk for multi-chunk operations. Flash update and checksum paths are sensitive to sequencing and semaphore ownership. `igc_set_ltr_i225()` derives latency thresholds from buffer size and speed; its `size < 0` guard is effectively dead with the visible masking logic.
