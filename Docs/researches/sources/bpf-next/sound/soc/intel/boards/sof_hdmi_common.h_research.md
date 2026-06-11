# Research: sources/bpf-next/sound/soc/intel/boards/sof_hdmi_common.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_hdmi_common.h`
- Purpose: Minimal shared HDMI state header for SOF Intel board drivers.
- Important symbols/config: Defines `IDISP_CODEC_MASK` and `struct sof_hdmi_private` with `hdmi_comp` and `idisp_codec`.
- Dependencies/integration: Embedded inside `sof_card_private` and `intel_mc_ctx`; late-probe helpers use it to decide whether and where to build HDMI controls.
- Risks/study notes: The mask constant is duplicated in several C files; consistency matters.
