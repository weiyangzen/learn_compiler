# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_i225.h

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_i225.h`
- Purpose: small public header for i225-specific helpers.
- Important symbols/configuration: exports SW/FW semaphore APIs, NVM init/flash detection, EEE configuration, and LTR setup.
- Dependencies: expects `struct igc_hw` and integer typedefs from the surrounding driver headers.
- Integration role: lets generic MAC/base code call into i225-specific implementations without exposing the entire implementation file.
- Risks/study notes: narrow surface, but these functions are central to safe NVM/PHY arbitration and power-management behavior.
