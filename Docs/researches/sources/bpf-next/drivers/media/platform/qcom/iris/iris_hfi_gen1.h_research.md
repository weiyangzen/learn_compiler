# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1.h`
- Purpose: gen1-specific backend entry points.
- Important symbols/config: init hooks for command/response ops and `iris_hfi_gen1_get_instance()`.
- Dependencies/integration: lets higher layers select a protocol backend without exposing packet details.
- Risks/study notes: the instance factory returns a plain `struct iris_inst`, unlike gen2’s extended wrapper.
