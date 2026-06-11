# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/pipeline/interface/ia_css_pipeline_common.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/pipeline/interface/ia_css_pipeline_common.h`
- Small common enum header for stage execution kinds.
- `enum ia_css_pipeline_stage_sp_func` distinguishes raw-copy, binary-copy, isys-copy, and “no SP func” (regular ISP stage).
- Study note: `IA_CSS_PIPELINE_NO_FUNC` is semantically “pure ISP/binary stage,” not “invalid.”
