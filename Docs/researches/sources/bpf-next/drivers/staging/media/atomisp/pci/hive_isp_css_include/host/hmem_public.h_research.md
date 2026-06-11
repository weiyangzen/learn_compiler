# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/hmem_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/hmem_public.h`
Single-purpose API returning `sizeof_hmem(ID)`. The comment clarifies this is address-map footprint, not necessarily logical storage capacity. Integration is lightweight sizing/metadata; risk is misuse if callers assume internal usable bytes.
