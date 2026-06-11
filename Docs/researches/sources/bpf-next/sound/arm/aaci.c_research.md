# Research: sources/bpf-next/sound/arm/aaci.c

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/arm/aaci.c`
- Purpose: ARM PrimeCell PL041 AACI driver implementing AC97 register access, PIO-based PCM playback/capture, IRQ handling, PCM setup, codec discovery, and AMBA probe/remove.
- Important symbols/config: `aaci_ac97_select_codec()`/`aaci_ac97_read()`/`aaci_ac97_write()` implement slot-based AC97 transactions; `aaci_fifo_irq()` services half-full/half-empty FIFO interrupts with ARM inline assembly copies; `aaci_rule_channels()` constrains multichannel playback by AC97 slot availability; `aaci_probe_ac97()` creates the AC97 bus/mixer and assigns PCM slot maps.
- Dependencies/integration: depends on AMBA bus, AACI register map from `aaci.h`, ALSA AC97/PCM core, and per-channel runtime structs in `struct aaci`; probe registers one PCM with playback and capture streams and shared IRQ refcounting.
- Risks/study notes: data transfer is pure PIO in interrupt context, not DMA; playback and capture both use AACI channel 0/MMIO FIFO in the visible setup, so duplex behavior is tightly coupled to hardware semantics; the file contains a stale-looking “PM support is not complete” comment with `#undef CONFIG_PM`, but later still defines dev PM ops, so PM intent is not cleanly expressed.
