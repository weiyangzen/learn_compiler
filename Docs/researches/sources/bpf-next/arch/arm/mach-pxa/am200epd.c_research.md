# Research: sources/bpf-next/arch/arm/mach-pxa/am200epd.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/am200epd.c`
Purpose: board driver for the AM200 EPD kit using `metronomefb` on Gumstix/PXA. Key symbols/config: panel selection via module param `panel_type`, framebuffer modes in `am200_fb_mode_*`, GPIO setup in `am200_init_gpio_regs()`, framebuffer-sharing notifier `am200_fb_notif`, and `am200_board` callbacks consumed by `metronomefb`. Dependencies/integration: depends on PXA MFP configuration, generic framebuffer registration, GPIO IRQ on `RDY_GPIO_PIN`, and a platform device named `"metronomefb"`; `am200_presetup_fb()` abuses `pxa_set_fb_info()` to reserve larger video memory. Risks/study notes: the fb notifier hack is explicitly called “terrible”; `am200_fb_info.modes` is mutated in place to over-allocate memory, so callers must understand that apparent mode geometry is intentionally distorted before the PXA FB driver is registered.
