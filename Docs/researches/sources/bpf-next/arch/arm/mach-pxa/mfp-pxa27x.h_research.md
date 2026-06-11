# Research: sources/bpf-next/arch/arm/mach-pxa/mfp-pxa27x.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa27x.h`
Purpose: PXA27x-specific pinmux macro catalog, much larger than PXA25x because of added peripherals and alternate routes. Key symbols/config: GPIO defaults, clock/I2C/UART/BTUART/AC97/I2S/SSP/LCD/keypad/USB/QCI/MSL/MMC mappings, plus helpers like `GPIOxx_LCD_TFT_16BPP` and AC97 warm-reset workaround macros. Dependencies/integration: used by board files and `pxa27x_configure_ac97reset()` to drive the `pxa2xx_mfp` runtime layer. Risks/study notes: comments call out special bidirectional pins and Power I2C override behavior; several signals have multiple legal mux options, so board code must choose consistently.
