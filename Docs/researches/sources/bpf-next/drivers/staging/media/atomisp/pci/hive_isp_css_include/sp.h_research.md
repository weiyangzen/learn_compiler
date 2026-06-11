# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/sp.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/sp.h`
Wrapper for SP cell APIs. It includes `sp_local.h`, defines `STORAGE_CLASS_SP_H/C`, and chooses `sp_public.h` or `sp_private.h` via `__INLINE_SP__`. Like `isp.h`, it is compile-time plumbing.
