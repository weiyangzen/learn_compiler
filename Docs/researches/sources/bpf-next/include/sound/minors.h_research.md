# Research: sources/bpf-next/include/sound/minors.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/minors.h`
- Defines ALSA device minor-number layout for native and OSS compatibility devices.
- Important symbols: `SNDRV_MINOR_*`, device-type enums/macros, per-card/device extraction helpers, and OSS aliases/types.
- Dependencies: Kconfig choice of dynamic vs fixed minors.
- Integration role: stable numbering contract for char-device registration and autoload aliases.
- Risks/study notes: meaning of type constants changes under `CONFIG_SND_DYNAMIC_MINORS`; code must use symbolic helpers instead of hardcoded numbers.
