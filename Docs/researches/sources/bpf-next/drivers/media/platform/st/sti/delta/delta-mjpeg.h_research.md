# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg.h`
- Purpose: MJPEG-specific shared structures and parser declaration.
- Important symbols: `struct mjpeg_component`, `struct mjpeg_header`, `MJPEG_MAX_COMPONENTS`, `delta_mjpeg_read_header()`.
- Dependencies: includes `delta.h`.
- Integration role: used by both header parser and MJPEG backend to cache parsed stream metadata.
- Risks: component entries are defined but not actually filled by the parser in this subset; only header count/size fields are consumed.
- Study notes: minimal codec-local state container, not a complete JPEG syntax model.
