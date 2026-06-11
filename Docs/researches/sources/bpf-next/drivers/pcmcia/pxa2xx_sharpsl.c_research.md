# Research: sources/bpf-next/drivers/pcmcia/pxa2xx_sharpsl.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/pxa2xx_sharpsl.c`
Board-specific PCMCIA support for Sharp SL devices using Scoop hardware, implemented as `struct pcmcia_low_level sharpsl_pcmcia_ops` and registered either through `sa11xx` legacy init or a synthetic `pxa2xx-pcmcia` platform device. Important routines are reset/power sequencing (`sharpsl_pcmcia_init_reset`), hardware init, socket-state sampling from Scoop registers, and `sharpsl_pcmcia_configure_socket`. Dependencies are Scoop register helpers, `platform_scoop_config`, machine-ID conditionals, and the PXA2xx core driver. Risks/study notes: register bit usage is heavily literal, interrupt-mask construction uses `skt->status` rather than the incoming `socket_state_t`, and multiple board quirks are embedded inline.
