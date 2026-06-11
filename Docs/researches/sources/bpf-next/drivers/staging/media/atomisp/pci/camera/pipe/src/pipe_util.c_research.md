# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_util.c

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_util.c`
**Purpose:** implements the simple pipe utility helpers. **Key symbols:** `ia_css_pipe_util_pipe_input_format_bpp`, `ia_css_pipe_util_create_output_frames`, `ia_css_pipe_util_set_output_frames`. **Deps/integration:** delegates BPP calculation to `ia_css_util_input_format_bpp()` and standardizes output-port array initialization. **Risks/study notes:** correctness inherits the format-to-BPP table from `util.c`; bounds checking is assert-only.
