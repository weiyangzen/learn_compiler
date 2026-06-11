# Research: sources/bpf-next/sound/hda/controllers/cix-ipbloq.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/controllers/cix-ipbloq.c`
Purpose: platform HDA controller driver for CIX IPBLOQ hardware.

Important symbols/configuration:
- `struct cix_ipbloq_hda` adds reset/clock handles around embedded `struct azx`.
- Defaults: `CIX_IPBLOQ_JACKPOLL_DEFAULT_TIME_MS`, `CIX_IPBLOQ_POWER_SAVE_DEFAULT_TIME_MS`.
- Sets controller quirks: polling mode, `not_use_interrupts`, aligned MMIO, fixed DMA stop delay, and an address offset `CIX_IPBLOQ_SKY1_ADDR_HOST_TO_HDAC_OFFSET`.

Dependencies:
- Platform reset/clock frameworks, reserved memory, runtime PM.
- Shared `azx_*` controller helpers and HDA bus helpers.

Integration role:
- Initializes transport resources, creates the ALSA card/controller, powers hardware via runtime PM, then probes codecs and enables default power save.
- Uses standard IRQ handler `azx_interrupt` but also disables command/response interrupt usage internally.

Risks:
- `dma_set_mask_and_coherent()` return value is ignored.
- Runtime resume asserts and deasserts reset every time; failures after clock enable do not unwind clocks.
- `chip->bus.core.polling_mode = 1` plus `not_use_interrupts = 1` indicate nonstandard command/response flow; latency/CPU cost likely trades off against broken interrupt behavior.

Study notes:
- This driver is a useful example of a controller that reuses `azx` but overrides bus behavior heavily for SoC-specific constraints.
