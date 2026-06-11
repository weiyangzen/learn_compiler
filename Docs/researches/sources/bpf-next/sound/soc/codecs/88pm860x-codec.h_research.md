# Research: sources/bpf-next/sound/soc/codecs/88pm860x-codec.h

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/codecs/88pm860x-codec.h`
- Purpose: register map and public interface for the 88PM860x codec driver.
- Key symbols/config: register addresses for PCM/I2S/audio-path control, clock-direction constants, jack-detect bit definitions, and exported helper prototypes for headset/mic jack registration.
- Integration/risks/study: shared with machine/board code that wants the jack-detect helpers or symbolic register names. The visible mismatch `PM860X_SHORTS = 0x3b` vs the C file’s `REG_SHORTS = 0xeb` is the main thing to verify before reusing these constants elsewhere.
