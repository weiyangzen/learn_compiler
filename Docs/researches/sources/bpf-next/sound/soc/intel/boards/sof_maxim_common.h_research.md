# Research: sources/bpf-next/sound/soc/intel/boards/sof_maxim_common.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_maxim_common.h`
- Purpose: Public header for Maxim helper APIs and canonical device-name/DAI-name macros.
- Important symbols/config: Defines macros for MAX98373, MAX98390, MAX98357A, and MAX98360A device identities and declares corresponding `*_dai_link()` and codec-conf helpers.
- Dependencies/integration: Consumed by multiple board drivers to patch amp BE links after generic link creation.
- Risks/study notes: Several macros omit `i2c-` (e.g. MAX98357A/MAX98360A) because those codecs enumerate differently; callers need the correct helper, not just a name macro.
