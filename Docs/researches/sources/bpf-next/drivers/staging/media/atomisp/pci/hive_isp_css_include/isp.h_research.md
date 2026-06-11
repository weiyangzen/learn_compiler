# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/isp.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/isp.h`
Wrapper for the ISP-cell API. It uses `isp_local.h`, defines `STORAGE_CLASS_ISP_H/C`, and switches on `__INLINE_ISP__`; the `#else` comment has a typo (`__INLINE_iSP__`), but the preprocessor logic is unaffected. This is another build-time surface-management header.
