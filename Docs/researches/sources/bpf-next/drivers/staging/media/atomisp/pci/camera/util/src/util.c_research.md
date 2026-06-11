# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/camera/util/src/util.c

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/camera/util/src/util.c`
**Purpose:** implements format/BPP mapping and basic validation helpers. **Key symbols:** `ia_css_util_input_format_bpp`, `ia_css_util_check_*`, `ia_css_util_is_input_format_raw/yuv`, `ia_css_util_res_leq`, `ia_css_util_resolution_is_zero`. **Deps/integration:** used by pipe utilities and binary descriptor setup to validate input and derive raw bit depth. **Risks/study notes:** `ATOMISP_INPUT_FORMAT_RGB_565` returning `65` is an obvious visible bug/typo with downstream descriptor impact; RAW14/RAW16 are intentionally excluded from “raw input format” support except copy paths.
