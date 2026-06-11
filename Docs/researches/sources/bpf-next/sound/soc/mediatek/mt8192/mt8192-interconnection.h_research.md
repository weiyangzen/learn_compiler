# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-interconnection.h

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-interconnection.h`
- Defines the symbolic input-port IDs used throughout DAPM mixer tables and connection register programming.
- Important symbols: low-numbered `I_*` constants map to the base connection space; `I_32_OFFSET` and the later `I_*` macros represent ports in the secondary connection-bank numbering.
- Dependencies: heavily used by `mt8192-dai-adda.c`, `mt8192-dai-i2s.c`, and `mt8192-dai-pcm.c`.
- Integration role: this header is the shared routing vocabulary that lets DAPM mix tables describe which upstream signal can feed which hardware connection bit.
- Study note: because these values are consumed directly by `SOC_DAPM_SINGLE_AUTODISABLE()` declarations, any mismatch with hardware register layout would corrupt the audio graph without type-level protection.
