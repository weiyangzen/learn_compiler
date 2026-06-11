# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-core.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-core.h`
- Purpose: master shared header for VIVID state, limits, menu-routing globals, per-format metadata, buffer wrapper, and the very large `struct vivid_dev`.
- Important symbols/config: constants like `MAX_INPUTS`, `MAX_OUTPUTS`, `MAX_HDMI_OUTPUTS`, `MAX_MENU_ITEMS`; globals for HDMI/S-Video menu mapping; `struct vivid_fmt`, `struct vivid_buffer`, `struct vivid_cec_xfer`, `struct vivid_dev`; inline helpers such as `vivid_is_hdmi_cap()` and `vivid_is_svid_out()`.
- Dependencies/integration/risk: pulls in fb, workqueue, CEC, vb2-v4l2, V4L2 core/control/device APIs, TPG, RDS, and VBI generation support. Study note: this header is the state map for the whole driver; understanding which fields belong to routing, controls, queues, threads, or error injection is essential before reading any individual vivid subsystem.
