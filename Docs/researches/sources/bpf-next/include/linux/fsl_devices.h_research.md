# Research: sources/bpf-next/include/linux/fsl_devices.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl_devices.h`
Purpose: legacy-ish Freescale platform-data definitions for USB, SPI, PCMCIA, and deep-sleep detection.
Key symbols/config: USB controller/PHY mode enums, `struct fsl_usb2_platform_data`, port-enable flags, `struct fsl_spi_platform_data` and SPI mode flags, `struct mpc8xx_pcmcia_ops`, `fsl_deep_sleep()`.
Dependencies/integration: platform-device based drivers rather than newer pure-DT discovery paths.
Risks/study notes: `fsl_usb2_platform_data` is dense with erratum flags and suspend-save fields; board code must populate it carefully. `fsl_deep_sleep()` compiles to a stub unless both PPC83xx and suspend support are enabled.
