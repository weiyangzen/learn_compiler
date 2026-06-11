# Research: sources/bpf-next/sound/hda/codecs/cirrus/Makefile

Source group: `group-004219-cffbf640362b`
Grouped report: `Docs/researches/groups/group-004219-cffbf640362b_research.md`

## `sources/bpf-next/sound/hda/codecs/cirrus/Makefile`
Purpose: build wiring for the Cirrus codec subdirectory.

Important symbols/configuration:
- `subdir-ccflags-y += -I$(src)/../../common` adds a shared include path.
- Objects:
  - `snd-hda-codec-cs420x-y := cs420x.o`
  - `snd-hda-codec-cs421x-y := cs421x.o`
  - `snd-hda-codec-cs8409-y := cs8409.o cs8409-tables.o`
- Final module selection is driven by the matching `CONFIG_SND_HDA_CODEC_*` symbols.

Dependencies/integration:
- CS8409 is split between logic (`cs8409.c`) and large board/data tables (`cs8409-tables.c`).
- The common include path suggests shared HDA helper headers outside this directory.

Risks:
- Very little logic here; the main maintenance risk is object list drift if source files change.
- CS8409’s multi-object module means data/code coupling is cross-file by design.

Study notes:
- Useful for mapping Kconfig symbols to actual compilation units.
- Confirms `cs8409.h` is shared between both CS8409 source files.
