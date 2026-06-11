# Research: sources/bpf-next/drivers/staging/iio/Makefile

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/iio/Makefile`
- Purpose: build aggregation for staging IIO subdirectories.
- Key symbols/config: unconditional `obj-y +=` entries for `accel/`, `adc/`, `addac/`, `frequency/`, `impedance-analyzer/`.
- Dependencies/integration: each subdir internally gates objects by its own `CONFIG_*`.
- Risks/study notes: directory inclusion is unconditional at this level, so symbol gating happens deeper.
