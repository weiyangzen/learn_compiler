# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-ctrls.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-ctrls.c`
Central V4L2 control registry for the vivid test driver: it defines custom control IDs, `v4l2_ctrl_ops`, and `v4l2_ctrl_config` objects for generic test controls, video/capture/output state, radio, SDR, metadata, framebuffer, streaming error injection, and touch. `vivid_create_controls()` is the integration hub: it initializes per-function control handlers, conditionally instantiates controls from feature flags (`show_ccs_cap`, `show_ccs_out`, `no_error_inj`, `has_sdtv`, HDMI presence), clusters related controls, then merges handlers into each `video_device`’s `ctrl_handler`; `vivid_free_controls()` tears them down. Key dependencies are V4L2 ctrl core, test-pattern generator helpers (`tpg_*`), framebuffer helpers, VB2 queues, CEC, and global HDMI/S-Video routing/workqueue state. Main risks are the size and breadth of the switch-based state mutations, mixed locking around global routing skip masks/workqueues, and the deliberate error-injection/disconnect controls that intentionally destabilize later behavior.
