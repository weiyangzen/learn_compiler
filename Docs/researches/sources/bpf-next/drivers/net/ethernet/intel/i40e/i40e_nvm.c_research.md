# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_nvm.c

Source group: `group-002489-2ab8b0182385`
Grouped report: `Docs/researches/groups/group-002489-2ab8b0182385_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_nvm.c`
- Purpose: implements Shadow RAM/NVM access for the i40e device, including init, lock acquisition, word/buffer reads, AQ-based writes, checksum maintenance, and a firmware-facing NVM update command state machine.
- Important symbols: `i40e_init_nvm()` derives `hw->nvm.sr_size` from `I40E_GLNVM_GENS` and rejects blank mode via `I40E_GLNVM_FLA_LOCKED_MASK`; `i40e_acquire_nvm()` / `i40e_release_nvm()` wrap AQ resource ownership and track `hw->nvm.hw_semaphore_timeout`; `i40e_read_nvm_*` choose between direct `SRCTL` access and Admin Queue (`AQ`) access based on `I40E_HW_CAP_AQ_SRCTL_ACCESS_ENABLE`; `i40e_calc_nvm_checksum()` skips the checksum word, VPD region, and PCIe ALT autoload module; `i40e_nvmupd_command()` dispatches a multi-state update protocol across `INIT`, `READING`, `WRITING`, and wait states.
- Dependencies: relies on MMIO helpers `rd32`/`wr32`, delay primitives (`udelay`, `usleep_range`), bit helpers (`BIT`, `FIELD_GET`, `test_bit`), AQ entry points such as `i40e_aq_request_resource`, `i40e_aq_read_nvm`, `i40e_aq_update_nvm`, `i40e_aq_erase_nvm`, and internal memory helpers `i40e_allocate_virt_mem` / `i40e_free_virt_mem`.
- Integration role: this is the low-level persistence path behind shared-code NVM reads and firmware update flows; it also bridges asynchronous AQ completion handling through `i40e_nvmupd_check_wait_event()` and `i40e_nvmupd_clear_wait_state()`, using `hw->aq.arq_mutex` to serialize state updates against AdminQ event processing.
- Risks: the update state machine is concurrency-sensitive and depends on correct AQ event ordering; `i40e_validate_nvm_checksum()` ignores the return value of `__i40e_read_nvm_word()` when fetching the stored checksum; AQ read/write helpers mostly log range/sector violations and return generic `-EIO`; partial reads update `*words`, so callers must check both status and count.
- Study notes: pay attention to the two access models (`SRCTL` vs AQ), the sector-boundary rules in `i40e_read_nvm_aq()` / `i40e_write_nvm_aq()`, and the way `last_command`, `nvm_wait_opcode`, and `nvm_release_on_done` control long-running update transactions.
