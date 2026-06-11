# Research: sources/bpf-next/drivers/media/cec/Kconfig

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/Kconfig`
- Purpose: CEC-specific configuration layer defining the core feature flags and driver menu.
- Important symbols/config: hidden core toggles `CEC_CORE`, `CEC_NOTIFIER`, `CEC_PIN`; user-visible `MEDIA_CEC_RC`, `CEC_PIN_ERROR_INJ`, and `MEDIA_CEC_SUPPORT`.
- Dependencies/integration: `MEDIA_CEC_RC` ties CEC events into RC only when `CEC_CORE` and `RC_CORE` are compatible; driver submenus are sourced only when `MEDIA_CEC_SUPPORT` is enabled.
- Risks/study notes: `CEC_CORE` itself is not directly user-prompted here; it is selected by individual drivers. RC integration and pin error injection are optional feature slices on top of the same core.
