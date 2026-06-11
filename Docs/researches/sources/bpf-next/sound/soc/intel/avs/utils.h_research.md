# Research: sources/bpf-next/sound/soc/intel/avs/utils.h

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/utils.h`
- Purpose: small helper header for machine-description data and SSP/TDM formatting utilities.
- Important symbols: `struct avs_mach_pdata`, inline helpers `avs_mach_singular_ssp`, `avs_mach_ssp_port`, `avs_mach_singular_tdm`, `avs_mach_get_ssp_tdm`, and `AVS_STRING_FMT`.
- Dependencies: `snd_soc_acpi_mach` and HDA codec types.
- Integration role: consumed by topology/PCM code to interpret platform ACPI machine data and generate SSP/TDM-specific names/config.
- Risks/study notes: helpers assume `mach->pdata` points to `struct avs_mach_pdata`; singular-SSP/TDM checks gate several dynamic naming and topology specialization paths, so multi-link machines fall back to static topology strings.
