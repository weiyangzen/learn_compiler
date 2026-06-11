# Research: sources/bpf-next/sound/soc/intel/common/sof-function-topology-lib.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/intel/common/sof-function-topology-lib.h`
Purpose: public declaration for the separated-topology helper.

Important symbols/configuration: single prototype `sof_sdw_get_tplg_files(...)`.

Dependencies/integration: consumers need `struct snd_soc_card` and `struct snd_soc_acpi_mach` from included ASoC headers elsewhere. Header guard name still references “GET_TPLG”, matching the feature rather than the filename.

Risks/study notes: header provides no local includes, so it assumes including C units already have the necessary type declarations in scope.
