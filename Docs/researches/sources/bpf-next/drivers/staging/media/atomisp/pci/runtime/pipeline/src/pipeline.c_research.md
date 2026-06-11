# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/pipeline/src/pipeline.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/pipeline/src/pipeline.c`
- Implements pipeline/thread bookkeeping, stage allocation/teardown, stage auto-frame allocation, start/stop signaling to SP, stop detection, and in/out port configuration.
- Important logic: `pipeline_num_to_sp_thread_map` / `pipeline_sp_thread_list`, `pipeline_stage_create`, `ia_css_pipeline_create_and_add_stage`, `ia_css_pipeline_finalize_stages`, `ia_css_pipeline_start/request_stop`, and `ia_css_pipeline_configure_inout_port`.
- Risks/study notes: several visible sharp edges exist. `ia_css_pipeline_start` hardcodes `pipe_num = 0` when initializing the SP pipeline, while other APIs use `pipeline->pipe_num`; `ia_css_pipeline_get_sp_thread_id` rejects keys `>= IA_CSS_PIPE_ID_NUM` despite `IA_CSS_PIPELINE_NUM_MAX` being larger; mapping/state globals are process-wide and not synchronized.
