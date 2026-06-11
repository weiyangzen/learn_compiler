# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_stream2mmio_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_stream2mmio_public.h`
State inspection and register access API for `stream2mmio`, including controller-wide state, per-SID state, raw register load/store, and dump/print helpers. It is split into NCI and DLI like other host headers. Risks are opaque SID/controller types and the reliance on raw register offsets with no visible bounds.
