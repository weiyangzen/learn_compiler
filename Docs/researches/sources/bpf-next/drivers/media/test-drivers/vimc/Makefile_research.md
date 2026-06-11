# Research: sources/bpf-next/drivers/media/test-drivers/vimc/Makefile

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/Makefile`
- Purpose: build recipe for the `vimc` module, aggregating core, common helpers, streamer, capture, debayer, scaler, sensor, and lens objects under `CONFIG_VIDEO_VIMC`.
- Risks/study notes: this is the authoritative list of compiled entity types in the provided subset; missing objects here would remove whole topology nodes even if code exists elsewhere.
