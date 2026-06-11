# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/iwl-context-info.h

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/iwl-context-info.h`
Purpose: older/common context-info ABI for iwlwifi PCIe firmware bootstrap. Important symbols: `iwl_context_info_flags`, packed structs for version/control/RBD/HCMD/dump/PNVM/DRAM maps, and helpers like `iwl_pcie_ctxt_info_init()` and `iwl_pcie_init_fw_sec()`. Integration role: provides the base context image written to device-visible memory before firmware start, especially for RX ring, command queue, paging, and debug buffers. Risks/study notes: this is another strict ABI surface; `IWL_MAX_DRAM_ENTRY`, ring sizes, and field units (“DWs” vs bytes) are easy places for misconfiguration.
