# Research: sources/bpf-next/arch/arm/mach-pxa/mfp-pxa25x.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa25x.h`
Purpose: PXA25x-specific pinmux macro catalog. Key symbols/config: `GPIO*_GPIO` defaults plus alternate-function macros for clocks, chip selects, PCMCIA, UARTs, FICP, PWM, AC97, I2S, SSP, MMC, and LCD; grouped helpers like `GPIOxx_LCD_TFT_16BPP`. Dependencies/integration: callers pass these encoded constants to `pxa2xx_mfp_config()`. Risks/study notes: this is declarative data, but collisions are easy because many pins offer multiple incompatible roles; low-power state is encoded in the macro for outputs.
