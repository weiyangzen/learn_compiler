# Research: sources/bpf-next/arch/arm/mach-s3c/setup-fb-24bpp-s3c64xx.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/setup-fb-24bpp-s3c64xx.c`
- Purpose: configures LCD data pins for 24bpp mode by muxing GPI[0..15] and GPJ[0..11] to special function 2.
- Dependencies/integration: board LCD platdata points `.setup_gpio` at `s3c64xx_fb_gpio_setup_24bpp()`. Risk: assumes this exact pinout and does not touch timing/power.
