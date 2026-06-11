# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_devids.h

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_devids.h`
Purpose: catalog of supported Intel ICE PCI device and some subdevice IDs.

- Important symbols/config: macros for E810/E822/E823/E825/E830/E835 family variants, grouped by media/form factor; additional subdevice IDs for E810T variants.
- Dependencies: none beyond inclusion.
- Integration role: hardware identification table support for probe/feature gating elsewhere in the driver.
- Risks/study notes: purely declarative, but these IDs are effectively part of device support policy; changes here alter which adapters can match the driver.
