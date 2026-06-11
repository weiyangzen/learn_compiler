# Research: sources/bpf-next/sound/soc/ux500/ux500_msp_dai.h

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/ux500/ux500_msp_dai.h`
- Purpose: shared constants and private driver-data definition for the Ux500 MSP DAI layer.
- Important symbols: supported rates/formats (`UX500_I2S_RATES`, `UX500_I2S_FORMATS`), frame-period constants, `enum ux500_msp_clock_id`, and `struct ux500_msp_i2s_drvdata`.
- Dependencies/integration: included by `ux500_msp_dai.c`; references hardware-layer types from `ux500_msp_i2s.h`.
- Risks: header exposes mutable internals (`fmt`, masks, OPP flag) to the implementation without encapsulation.
- Study notes: `UX500_I2S_FORMATS` is only `S16_LE`, even though some hw_params paths inspect `S32_LE`; that mismatch is worth checking in surrounding code.
