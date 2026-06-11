# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/vmem_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/vmem_public.h`
Stub host header that only includes `isp.h` for `tmemvectoru`-related types. It exports no VMEM API of its own, so its integration role is type propagation. Risk is hidden coupling: consumers may pull in far more ISP definitions than expected.
