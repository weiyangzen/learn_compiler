# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/modes/interface/isp_types.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/modes/interface/isp_types.h`
Collects common ISP-side data-path types: `sh_stream_format` enum for receiver/input-formatter stream classes and `s_isp_frames`, a large struct of frame base-address pointers covering many pipeline variants. It is pure ABI/schema for shared frame address passing between SP/ISP/host. Risk/study note: raw `char *` addresses and many optional fields make this layout fragile and easy to misuse.
