# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_mac.h

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_mac.h`
- Purpose: public declarations for generic MAC helper routines and management-mode enum.
- Important symbols/configuration: exports link/flow-control helpers, semaphore release, RX address setup, multicast programming, and speed/duplex accessors; defines `enum igc_mng_mode`.
- Dependencies: includes `igc_hw.h`, `igc_phy.h`, and `igc_defines.h`, so it sits at the interface between generic MAC logic and the rest of the driver.
- Integration role: header consumed by implementation and by other driver layers that need generic MAC services via direct calls rather than function pointers.
- Risks/study notes: the declared helpers are stateful and hardware-facing; callers must generally ensure the device is powered, reset-safe, and serialized appropriately.
