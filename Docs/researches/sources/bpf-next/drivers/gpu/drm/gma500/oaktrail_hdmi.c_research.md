# Research: sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_hdmi.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_hdmi.c`
- Purpose: Oaktrail HDMI encoder/connector support, including DPLL programming, HDMI block init/reset, DPMS, mode validation/detection, save/restore, and connector registration.
- Key symbols/config: raw HDMI MMIO offsets/macros dominate this file; `oaktrail_crtc_hdmi_mode_set()` is the main pipe-B-only mode programming path; `oaktrail_hdmi_find_dpll()` derives `np/nr/nf`; `oaktrail_hdmi_setup()` discovers HDMI PCI device `8086:080d`, enables it, maps MMIO, and initializes HDMI I2C.
- Dependencies/integration/risks: integrated by Oaktrail chip setup and encoder registration; depends on the separate HDMI I2C file for DDC/EDID and on `oaktrail_hdmi_dev` from `oaktrail.h`. Visible risks: EDID path currently falls back to a built-in `raw_edid` regardless of actual hardware (`FIXME` left in place), connector `.destroy` is empty, and many magic register constants lack symbolic explanation.
