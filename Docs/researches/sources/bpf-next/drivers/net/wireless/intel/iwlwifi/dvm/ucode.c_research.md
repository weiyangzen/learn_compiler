# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/ucode.c

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/ucode.c`
Handles DVM firmware bring-up and calibration sequencing: XTAL/temp calibration payload preparation, calibration config command emission, ALIVE wait/validation, queue-to-FIFO enablement, and init-ucode calibration collection. Core flow is `iwl_load_ucode_wait_alive()` plus `iwl_run_init_ucode()`, with notification wait callbacks (`iwl_alive_fn`, `iwlagn_wait_calib`) and transport hooks like `iwl_trans_start_fw()` / `iwl_trans_stop_device()`. Integration depends on NVM calibration fields, BT coexistence setup, and transport notification infrastructure; risks are mostly version/capability mismatches, partial rollback on failure, and magic timing assumptions like the post-ALIVE `msleep(5)`.
