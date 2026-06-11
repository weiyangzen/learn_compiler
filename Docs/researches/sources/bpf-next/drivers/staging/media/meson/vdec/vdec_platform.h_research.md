# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec_platform.h

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_platform.h`
Declares revision enum values and the `vdec_platform` descriptor carrying format table pointer, count, and hardware revision. This is the shared contract consumed by probe/startup code and revision-gated logic such as the HEVC power path. Study note: revisions are semantic switches, not just identifiers.
