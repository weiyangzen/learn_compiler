# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/ni_mseries.c

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/ni_mseries.c`
- Purpose: family register-encoding table for M-series routing, including DAQ-STC2-era extensions.
- Important symbols/configuration:
  - `ni_mseries_route_values` with `.family = "ni_mseries"`.
  - `Gi_SRC(...)` is used in counter-source encodings to represent subselect state.
  - File-level `GATE SELECT NOTE` says `CtrAux` and `CtrArmStartTrigger` values are undocumented and inferred.
- Visible routing shape:
  - PFI outputs (`NI_PFI(0..15)`) are broad and near-identical, exposing trigger lines, counter signals, AI/AO timing, digital timing, frequency output, comparison events, SCXI trigger, strobe, and `NI_PFI_DO`.
  - Trigger lines act as shared backplane outputs from RTSI-board lines, counter signals, AI/AO triggers, ref clock, and `NI_RGOUT0`.
  - `NI_RTSI_BRD(0..3)` outputs are sourced from selected PFI, counter, AI/AO pause, frequency, and comparison signals.
  - Counter source/gate/aux/A/B/Z/armstart tables show a mix of documented mappings and explicit guesses.
  - AI/AO/DI/DO tables are richer than E-series, including `NI_AnalogComparisonEvent`, `NI_SCXI_Trig1`, `NI_CaseGround`, and extra digital timing paths.
- Dependencies: same route-value framework plus many NI signal constants/macros referenced by name.
- Integration role: this is the most feature-rich family table and likely backs boards like the generated PXIe routes when their family is M-series-like.
- Risks:
  - Repeated comments label several mappings as guesses derived from NI-MAX or examples, not formal docs.
  - Some values exceed 31 because M-series uses broader selector spaces and subselect composition.
  - Like other tables, `U(...)` marks known-but-unimplemented paths; absence of runtime support is intentional in many places.
- Study notes: read this table alongside the comments; the uncertainty annotations are critical for any modification or bug investigation.
