# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_acc_types.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_acc_types.h`
Large ABI-heavy header describing acceleration modes, cells, firmware blobs, ISP binary capabilities, and accelerator firmware packaging. Key items include `enum ia_css_acc_type`, `struct ia_css_blob_info`, `struct ia_css_binary_info/xinfo`, firmware info unions, and macros for navigating variable-layout accelerator blobs. Risks are substantial: many fields are offset-based, packed/aligned for binary compatibility, comments note refactoring debt and include-path fragility, and even small enum/layout changes would be firmware-visible.
