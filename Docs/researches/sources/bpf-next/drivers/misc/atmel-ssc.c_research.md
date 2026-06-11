# Research: sources/bpf-next/drivers/misc/atmel-ssc.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/atmel-ssc.c`
Purpose: shared platform driver and allocator for Atmel SSC peripherals, used by other subsystems such as audio.
Important symbols: global `ssc_list` plus `ssc_request()` / `ssc_free()` serialize ownership; per-SoC `atmel_ssc_platform_data` selects DMA/fslen support; `ssc_sound_dai_probe()` optionally auto-registers a sound DAI when the DT node advertises `#sound-dai-cells`.
Dependencies: platform bus, clocks, OF matching, Atmel SSC headers, and optionally the ASoC Atmel SSC DAI helper.
Integration role: provides discoverable SSC instances and lifecycle management to client drivers rather than exposing end-user interfaces directly.
Risks: ownership is single-user only; DT alias lookup mutates `pdev->id` during request; missing `#sound-dai-cells` silently disables audio-side integration.
Study notes: probe briefly enables the peripheral clock to disable all interrupts and clear status before registering the device in the global list.
