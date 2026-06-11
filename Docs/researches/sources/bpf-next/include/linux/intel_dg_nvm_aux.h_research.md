# Research: sources/bpf-next/include/linux/intel_dg_nvm_aux.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/intel_dg_nvm_aux.h`
Purpose: auxbus-facing data structures for Intel DG NVM devices.  
Important symbols: `INTEL_DG_NVM_REGIONS`, `struct intel_dg_nvm_region`, `struct intel_dg_nvm_dev`, and `auxiliary_dev_to_intel_dg_nvm_dev()`.  
Dependencies/integration: integrates with the auxiliary bus and resource management for NVM-related subdevices.  
Risks/study notes: exposes writable/erase behavior flags that likely affect safety-sensitive flash operations, but the policy logic is elsewhere.
