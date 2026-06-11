# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec_helpers.h

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_helpers.h`
- Purpose: public helper declarations for the Meson decoder stack.
- Important symbols: canvas setup, DOS/parser register accessors, AM21C size helpers, decoded-buffer completion helpers, timestamp helpers, PAR/DAR conversion, source-change notification, and abort.
- Integration role: shared utility surface used by core/hardware/codec code.
- Study notes: this header defines the reusable “host-side firmware protocol” primitives for the rest of the stack.
