# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-common.c

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-common.c`
- Purpose: shared video helpers used by vivid capture/output paths: format table, DV timings capability, loopback/source-change logic, planar conversion helpers, selection sanitization, and common V4L2 IOCTL utilities.
- Important symbols: `vivid_dv_timings_cap` defines supported BT timings; `vivid_formats[]` is the core pixel-format inventory, including single- and multi-planar variants plus per-format metadata (`bit_depth`, `vdownsampling`, `alpha_mask`, `can_do_overlay`); `vivid_get_format()` filters by `dev->multiplanar`; `fmt_sp2mp()` / `fmt_sp2mp_func()` bridge single-plane IOCTLs to the mp implementations.
- Dependencies: vivid core state, V4L2 timing/rect/event helpers, global routing arrays like `vivid_ctrl_hdmi_to_output_instance`.
- Integration role: central data/model layer for vivid video IOCTLs; capture/output files depend on it for valid format lookup, timings, and source-change notifications.
- Risks: `vivid_input_is_connected_to()` dereferences global instance/index tables and assumes they are coherent; `vivid_vid_can_loop()` requires strict format/field/size equality, so many seemingly similar routes will intentionally fail loopback.
- Study notes: the `vivid_formats[]` table is the main ABI-relevant source for bytes-per-line/plane counts and CSC capability flags; compare with `vivid_enum_fmt_vid()` to see what userspace can discover.
