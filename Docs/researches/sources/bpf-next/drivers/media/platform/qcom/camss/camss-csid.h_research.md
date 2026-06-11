# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid.h

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid.h`
Purpose: Public internal header for the CAMSS CSID block.

Important symbols/configuration: Defines pad numbering (`MSM_CSID_PAD_SINK`, first source pad, `MSM_CSID_MAX_SRC_STREAMS`), reset timeout, testgen mode enum, `csid_format_info`, `csid_testgen_config`, `csid_phy_config`, `csid_hw_ops`, `csid_subdev_resources`, and `csid_device`. Declares helpers for format lookup, registration, ID lookup, lite detection, HW version, and src-pad code resolution.

Dependencies/integration: Shared by common CSID code and all revision-specific implementations; it is the main contract between CAMSS resource descriptions and hardware ops.

Risks: `csid_hw_ops` has optional members like `reg_update`; callers must respect revision capabilities. `csid_device` stores both active formats and runtime state, so ordering assumptions in common/revision code matter.

Study notes: Read this first when tracing CSID code; it explains the layering and what each revision file is allowed to specialize.
