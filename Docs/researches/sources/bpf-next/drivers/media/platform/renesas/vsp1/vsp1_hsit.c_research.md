# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hsit.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hsit.c`
This implements the HSI/HST color transform blocks, which are modeled as two fixed-direction entities between `ARGB8888` and `AHSV8888`; the only real runtime hardware programming is enabling the matching block in `hsit_configure_stream()`. Important symbols are `hsit_enum_mbus_code()`, `hsit_set_format()`, and the `inverse` flag; the design is intentionally rigid, so the main study note is that pad format codes are determined by entity direction, not user choice.
