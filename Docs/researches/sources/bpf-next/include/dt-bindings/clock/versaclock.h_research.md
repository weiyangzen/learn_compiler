# Research: sources/bpf-next/include/dt-bindings/clock/versaclock.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/versaclock.h`
Purpose: defines output-type field values for VersaClock 5/6 family DT configuration. Important symbols are the `VC5_*` enumerators for `LVPECL`, `CMOS`, `HCSL33`, `LVDS`, `CMOS2`, `CMOSD`, and `HCSL25`. Dependencies/integration: a VersaClock driver likely reads these values from DT properties and programs output pad mode accordingly. Risks/study notes: this is not a clock ID table but a field-value enum; using the wrong constant changes electrical signaling, not clock selection.
