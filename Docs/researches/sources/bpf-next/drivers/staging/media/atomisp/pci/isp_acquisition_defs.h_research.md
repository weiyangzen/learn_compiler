# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp_acquisition_defs.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp_acquisition_defs.h`
Register map, token encoding, and MIPI packet/type constants for the ISP acquisition unit. It defines register IDs/widths/reset values, FSM widths, command/ack token layouts, packet fields, and all supported MIPI data-type IDs. This is ABI-defining hardware metadata used by any code that programs or decodes acquisition behavior. Study note: many numeric field positions are duplicated conceptually across capture/acquisition; consistency matters more than readability here.
