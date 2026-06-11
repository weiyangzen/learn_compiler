# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devids.h

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devids.h`
- Purpose: PCI device ID catalog for supported i40e adapters.
- Important symbols: `I40E_DEV_ID_*` constants for XL710/X710/X722 families and helper macro `I40E_IS_X710TL_DEVICE(d)`.
- Dependencies/integration: included wherever probe-time device identification or feature branching needs numeric device IDs.
- Risks/study notes: pure configuration/header data; changes here affect probe/support matrix and any device-specific conditionals keyed on these IDs.
