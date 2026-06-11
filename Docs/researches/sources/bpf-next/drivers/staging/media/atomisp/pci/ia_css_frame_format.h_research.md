# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_frame_format.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_frame_format.h`
Enumerates supported frame formats across RAW, RGB, YUV, binary, and CSI/MIPI layouts. It also documents a long list of places that assume the exact enum order, and defines `IA_CSS_FRAME_FORMAT_NUM` outside the enum for toolchain reasons. Risk is very high for any reorder/add/remove operation because this enum is duplicated across tables and firmware-side code.
