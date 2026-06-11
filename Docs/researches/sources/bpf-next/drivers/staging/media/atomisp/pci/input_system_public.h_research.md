# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_public.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_public.h`
Public aggregation header for input-system APIs, currently only including `isp2400_input_system_public.h`. This suggests the externally exposed input-system API is generation-specific and incomplete here. Risk is that consumers may accidentally depend on 2400-only surface area.
