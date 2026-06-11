# Research: sources/bpf-next/sound/pci/echoaudio/indigo.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigo.c`
- Card-definition unit for Indigo output-only cards with vmixer support.
- Important symbols/config: `INDIGO_FAMILY`, `ECHOCARD_HAS_SUPER_INTERLEAVE`, `ECHOCARD_HAS_VMIXER`, `ECHOCARD_HAS_STEREO_BIG_ENDIAN32`; `PX_*`/`BX_*`; loader + DSP firmware IDs; PCM capability limits up to 8 channels and 96 kHz.
- Dependencies: includes `indigo_dsp.c`, shared Echo DSP core, and `echoaudio.c`.
- Integration role: chooses the Indigo-specific hooks and exposes firmware requirements.
- Risks: like other Echo cards, behavior is compile-time composed; changing macros here changes generic code shape.
- Study notes: compare with `indigodj.c` and `indigoio.c`; those files differ mostly in bus counts and included DSP helpers.
