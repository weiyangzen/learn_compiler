# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_cmdline_parser_test.c

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_cmdline_parser_test.c`
- Purpose: broad KUnit coverage for `drm_mode_parse_command_line_for_connector()`.
- Important symbols:
  - Large family of parser tests covering force flags, resolutions, refresh, bpp, CVT/reduced blanking, interlace, margins, digital-vs-analog force semantics, rotation/reflection, TV mode options, and invalid inputs.
  - Parameter sets: `drm_cmdline_invalid_tests`, `drm_cmdline_tv_option_tests`
  - Synthetic connectors: `no_connector`, `connector_hdmi`, `connector_dvi`
- Dependencies: DRM connector and mode helpers plus KUnit.
- Integration role: regression net for kernel command-line display-mode parsing, which many DRM drivers consume indirectly.
- Risks:
  - This is parser-only coverage; it does not validate that every accepted mode string maps to a real probed mode later.
  - The file is long and table-driven, so extending it carelessly can make failures harder to localize.
- Study notes:
  - Good catalog of accepted and rejected cmdline grammar.
  - Pay attention to cases where connector type changes semantics, especially `D`/digital-force behavior and TV mode parsing.
