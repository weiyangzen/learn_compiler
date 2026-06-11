# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/pnvm.h

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/pnvm.h`
- Purpose: PNVM public API and naming helper.
- Important symbols/configuration: `iwl_pnvm_load()`, timeout constant `MVM_UCODE_PNVM_TIMEOUT`, `MAX_PNVM_NAME`, and inline `iwl_pnvm_get_fs_name()`.
- Dependencies/integration: ties together transport, notification wait state, and firmware metadata; file naming delegates to `iwl_drv_get_fwname_pre()`.
- Risks: file naming is derived mechanically from the firmware prefix, so packaging mismatches show up as missing `.pnvm` files rather than parse failures.
- Study notes: this header is intentionally small because almost all policy lives in `pnvm.c`.
