# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_stagedesc.c

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_stagedesc.c`
**Purpose:** fills `ia_css_pipeline_stage_desc` structs from binary or firmware inputs. **Key symbols:** the three exported descriptor builders. **Deps/integration:** sits immediately before pipeline assembly; copies frame arrays and stage mode metadata from `binary->info` or explicit arguments. **Risks/study notes:** only `ia_css_pipe_get_generic_stage_desc()` validates nulls robustly; the others assume valid inputs and may propagate bad pointers into pipeline state.
