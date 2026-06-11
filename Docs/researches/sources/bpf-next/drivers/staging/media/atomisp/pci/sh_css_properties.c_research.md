# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_properties.c

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_properties.c`
Purpose: fills a caller-provided `struct ia_css_properties` with hardcoded runtime properties for this ISP generation. `ia_css_get_properties()` sets `gdc_coord_one` from `gdc_get_unity(GDC0_ID) / HRT_GDC_COORD_SCALE`, marks `l1_base_is_index = true`, and forces `vamem_type = IA_CSS_VAMEM_TYPE_2`.

Dependencies: `ia_css_properties.h`, `ia_css_types.h`, `gdc_device.h`, and `assert_support.h`. Integration role: a low-level capability probe used by higher CSS layers instead of dynamic hardware discovery.

Risks/study notes: values are compile-time policy, not probed hardware state; if platform variants diverge, this function becomes a silent mismatch point.
