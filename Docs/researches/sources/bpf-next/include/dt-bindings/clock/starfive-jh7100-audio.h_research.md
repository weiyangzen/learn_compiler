# Research: sources/bpf-next/include/dt-bindings/clock/starfive-jh7100-audio.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/starfive-jh7100-audio.h`
Purpose: audio-subsystem-only clock IDs for JH7100. Important symbols: MCLK/BCLK/LRCLK paths for ADC/DAC/I2S/SPDIF/PDM plus bus and USB-related audio clocks, terminated by `JH7100_AUDCLK_END`. Dependencies/integration: used by the JH7100 audio clock provider and corresponding audio DT nodes. Risks/study: several pairs encode normal and inverted clocks (`*_BCLK_N`); consumers must request the exact variant rather than assuming polarity is configurable elsewhere.
