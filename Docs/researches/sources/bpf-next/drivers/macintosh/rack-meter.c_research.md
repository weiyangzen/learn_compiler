# Research: sources/bpf-next/drivers/macintosh/rack-meter.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/rack-meter.c`
Purpose: Xserve G5 front-panel CPU “VU meter” driver using I2S plus DBDMA to stream LED patterns.

Important symbols/configuration: `SAMPLE_COUNT`, `CPU_SAMPLING_RATE`; DMA layout `struct rackmeter_dma`; per-CPU sampling state `struct rackmeter_cpu`; main object `struct rackmeter`; `rackmeter_calc_sample()` converts 16 LED bytes into a serial sample word.

Dependencies: MacIO bus, DMA coherent allocation, DBDMA engine, I2S register programming, CPU usage accounting (`kernel_cpustat`), delayed work on CPU 0/1.

Integration role: MacIO driver bound to `i2s`; finds child `i2s-a` plus `lightshow` or virtual sound node, maps I2S/DMA resources, programs a looping DBDMA command ring, and periodically updates LED buffers based on CPU idle deltas.

Risks: explicitly assumes only CPUs 0 and 1 matter; no CPU hotplug handling; several `#if 0` blocks show incomplete integration with generic MacIO resources; IRQ “mark” protocol tolerates only limited stale interrupts before resetting DMA.

Study notes: DMA alternates between `buf1` and `buf2`, with STORE_WORD commands writing mark `1` or `2`; when both CPU bars are dark the driver pauses DMA to save work.
