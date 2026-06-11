# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/iwl-context-info-v2.h

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/iwl-context-info-v2.h`
Purpose: declares v2 PCIe “context info” and peripheral scratch layouts used to boot newer Intel devices. Important symbols: CSR addresses (`CSR_CTXT_INFO_ADDR`, `CSR_IML_*`), scratch flag enums (`iwl_prph_scratch_flags`, `_ext_flags`, `iwl_prph_scratch_mtr_format`), and packed ABI structs such as `iwl_prph_scratch`, `iwl_prph_info`, and `iwl_context_info_v2`; function prototypes cover allocation, kick/free, and PNVM/reduce-power payload loading. Integration role: this header defines the exact host-to-firmware boot contract, including ring addresses, MSI vectors, DRAM image maps, and scratch control blocks. Risks/study notes: all fields are firmware ABI, so packing, endianness, and size comments matter more than normal C style; changes here ripple into boot ROM / early firmware bring-up.
