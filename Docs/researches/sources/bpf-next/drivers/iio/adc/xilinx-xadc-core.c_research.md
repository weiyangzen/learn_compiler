# Research: sources/bpf-next/drivers/iio/adc/xilinx-xadc-core.c

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/adc/xilinx-xadc-core.c`
- Purpose: main IIO driver for Xilinx XADC/SYSMON across Zynq FIFO interface, AXI-XADC, and UltraScale system monitor variants.
- Important symbols/config: `struct xadc_ops` abstracts transport-specific register access, setup, IRQ handling, alarm updates, DCLK rate, and temperature calibration. Core logic covers channel templates, DT parsing, buffer/trigger setup, samplerate control, external mux handling, and per-platform IRQ paths.
- Dependencies: companion local header/events file, platform/OF match data, clock API, IIO triggered buffers/triggers/events, optional IRQ for AXI variants (`XADC_FLAGS_IRQ_OPTIONAL`).
- Integration role: unifies several hardware front-ends under one IIO interface with direct reads, threshold events, samplerate control, optional buffered EOS-trigger capture, and two software-visible triggers (`convst`, `samplerate`) for buffered-capable variants.
- Risks: Zynq transport depends on asynchronous FIFO completion and delayed re-unmasking of level-sensitive alarms; samplerate is forcibly capped at `150000` SPS to avoid interrupt storms; channel/event availability changes when IRQ is absent.
- Study notes: read this with `xilinx-xadc.h` and `xilinx-xadc-events.c`. The transport split is the organizing principle: Zynq FIFO path, AXI path, then shared channel/buffer logic.
