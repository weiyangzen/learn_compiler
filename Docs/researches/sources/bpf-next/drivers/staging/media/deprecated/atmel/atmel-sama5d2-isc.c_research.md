# Research: sources/bpf-next/drivers/staging/media/deprecated/atmel/atmel-sama5d2-isc.c

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/deprecated/atmel/atmel-sama5d2-isc.c`
SAMA5D2-specific ISC platform driver: it declares supported controller/input formats, gamma tables, SoC callback implementations for CSC/CBC/CC/RLP, DT endpoint parsing, probe/remove/runtime-PM, and async notifier registration. Dependencies are the shared ISC base plus platform clocks/IRQ/regmap/OF; integration role is binding real hardware resources and SoC policy into `struct isc_device`. Risks/study notes: several Bayer 10-bit entries use CFA configs that do not match the neighboring 8/12-bit variants and deserve verification, and the probe path mixes clock/provider/async registration with multiple cleanup labels.
