# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/output.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/output.c`
- Purpose: generic output registry and output-to-display / manager-ops glue layer.
- Important symbols: `omapdss_output_set_device()/unset_device()`, output registry functions, `omap_dss_find_output*()`, `omapdss_find_mgr_from_display()`, and manager-op dispatchers like `dss_mgr_connect()`.
- Dependencies: global output list protected by `output_lock`, device ref helpers like `omap_dss_get_device()/put_device()`, and externally installed `dss_mgr_ops`.
- Integration role: shared plumbing used by HDMI/SDI/VENC outputs to attach downstream devices and by callers to locate outputs/managers from DT or display objects.
- Risks: manager ops are a single global pointer with no lifetime protection beyond install/uninstall convention; output list iteration is mostly unlocked on read paths.
- Study notes: `omapdss_find_output_from_display()` walks `src` links back to the root output object, which is the key abstraction connecting panels/encoders to DSS outputs.
