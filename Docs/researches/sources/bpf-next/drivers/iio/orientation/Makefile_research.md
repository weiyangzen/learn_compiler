# Research: sources/bpf-next/drivers/iio/orientation/Makefile

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/orientation/Makefile`
- Purpose/integration: build glue for the orientation directory.
- Key symbols/config: emits `hid-sensor-incl-3d.o` and `hid-sensor-rotation.o` under their respective Kconfig symbols.
- Risks/study notes: no special logic beyond straightforward symbol-to-object mapping.
