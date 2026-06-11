# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_host_data.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_host_data.h`
Opaque host-data allocation API with `ia_css_host_data_allocate/free`. It depends on `ia_css_types.h` but does not expose the struct definition here. Study note: this is intentionally an ownership wrapper, so size/layout must be traced elsewhere.
