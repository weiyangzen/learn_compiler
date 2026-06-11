# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cirrus_scodec.c

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cirrus_scodec.c`
Tiny shared helper library that computes a per-speaker ID from GPIOs. The only exported symbol, `cirrus_scodec_get_speaker_id()`, supports either a fixed GPIO index or an ACPI/property-described `"spk-id"` GPIO array split across amps; it validates divisibility of GPIO count by `num_amps` and assembles a bitfield ID. Dependencies are the GPIO descriptor API and device property naming conventions. Main study/risk point is that this logic is duplicated almost verbatim in `cs35l41_hda.c`, so behavior changes need synchronization.
