# Research: sources/bpf-next/drivers/hid/hid-uclogic-params.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-uclogic-params.c`
Purpose: parameter-discovery engine for UC-Logic/Huion/UGEE/XP-Pen tablets. It probes device-specific USB string descriptors and interface topology, generates replacement report descriptors, and populates `uclogic_params` with per-interface rewrite rules.

Important symbols/configuration: core helpers include `uclogic_params_get_str_desc()`, `uclogic_params_pen_init_v1()/v2()`, `uclogic_params_frame_init_with_desc()`, `uclogic_params_get_desc()`, and cleanup functions; major device-family initializers are `uclogic_params_huion_init()`, `uclogic_params_ugee_v2_init()`, and `uclogic_params_init_ugee_xppen_pro()`; `uclogic_probe_interface()` sends magic interrupt data to enable full-function mode; `uclogic_params_parse_ugee_v2_desc()` extracts X/Y/pressure/button metadata from a vendor string descriptor.

Dependencies/integration: tightly coupled to `hid-uclogic-rdesc.*` templates and constants, plus `hid-uclogic-core.c` consumers of `struct uclogic_params`; uses USB string/control APIs, workqueues, and device/vendor/product/interface branching.

Risks: large amount of reverse-engineered protocol knowledge, magic descriptor indexes (`100`, `123`, `200`, `201`), and exact-length checks; many families are distinguished by VID/PID plus interface number, so firmware/interface changes can invalidate probing; some paths mark interfaces invalid rather than preserving generic behavior. Study notes: this is the key file for model support expansion; trace from `uclogic_params_init()` switch cases into family-specific probe paths.
