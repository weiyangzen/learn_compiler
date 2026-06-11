# Research: sources/bpf-next/sound/hda/codecs/cirrus/Kconfig

Source group: `group-004219-cffbf640362b`
Grouped report: `Docs/researches/groups/group-004219-cffbf640362b_research.md`

## `sources/bpf-next/sound/hda/codecs/cirrus/Kconfig`
Purpose: Kconfig entry point for Cirrus Logic HDA codec support, covering CS420x, CS421x, and CS8409.

Important symbols/configuration:
- `SND_HDA_CODEC_CIRRUS` gates the Cirrus submenu.
- `SND_HDA_CODEC_CS420X` and `SND_HDA_CODEC_CS421X` default to `y`, but are only individually user-visible under `EXPERT`.
- `SND_HDA_CODEC_CS8409` selects both `SND_HDA_GENERIC` and `SND_HDA_SCODEC_COMPONENT`.
- Informational `comment` blocks warn about autoload expectations when codec code is modular but core HDA is built-in.

Dependencies/integration:
- All codec drivers rely on `SND_HDA_GENERIC`.
- CS8409 additionally depends on the side-codec component framework via `SND_HDA_SCODEC_COMPONENT`.

Risks:
- Split built-in/module combinations can surprise users; the comments indicate autoload edge cases rather than enforcing them.
- CS8409 has stricter integration requirements than the legacy Cirrus codecs.

Study notes:
- This file describes feature surfacing and link-time dependencies, not runtime behavior.
- The `EXPERT` gating suggests CS420x/CS421x are treated as default-safe generic selections.
