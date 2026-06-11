# Research: sources/bpf-next/sound/pci/ac97/ac97_id.h

Source group: `group-004233-f42b23efe6fd`
Grouped report: `Docs/researches/groups/group-004233-f42b23efe6fd_research.md`

## `sources/bpf-next/sound/pci/ac97/ac97_id.h`
Purpose: shared AC97 codec ID constants used for matching and codec-specific behavior.

Important symbols/configuration: named `AC97_ID_*` macros for many common codecs plus masks like `AC97_ID_CS_MASK`. These values are referenced by the codec-ID tables and by register-validity / quirk checks in `ac97_codec.c`.

Dependencies/integration: included by `ac97_codec.c`; it is the canonical list of magic IDs for visible matching logic.

Risks: static ID tables must stay synchronized with the broader codec database and patch logic; stale or incomplete IDs degrade feature detection.

Study notes: this file is lookup data, not behavior. Useful mainly when tracing why a specific codec gets a given patch or validity rule.
