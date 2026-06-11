# Research: sources/bpf-next/drivers/gpu/drm/tiny/sharp-memory.c

Source group: `group-001815-67cc0dbd726a`
Grouped report: `Docs/researches/groups/group-001815-67cc0dbd726a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tiny/sharp-memory.c`
- Purpose: DRM driver for Sharp Memory LCDs over SPI, supporting mono framebuffer conversion and the panel’s special VCOM maintenance requirements.
- Important symbols/config: `struct sharp_memory_device` tracks mode, transfer buffer geometry, optional enable GPIO, and one of three VCOM strategies: software, external, or PWM. Transfer framing uses mode/address/dummy bit periods; `sharp_memory_set_tx_buffer_*()` prepares the on-wire layout, and `sharp_memory_spi_write()` bit-reverses every byte before transmission.
- Dependencies: SPI, optional enable GPIO, optional PWM, kthread support, GEM DMA shadow-plane helpers, mono conversion (`drm_fb_xrgb8888_to_mono()`), and DT property `"sharp,vcom-mode"`.
- Integration role: Probe derives the fixed display mode from OF/SPI match data, computes packed transmit pitch/size, starts VCOM generation if needed, builds a full DRM plane/CRTC/encoder/connector pipeline, and updates only dirty line ranges while expanding each dirty rect to whole lines.
- Risks/study notes: In software VCOM mode, a kthread periodically sends maintain-display packets and shares the transmit buffer/SPI bus via `tx_mutex`; this concurrency is central to correctness. Probe does not check `kthread_run()` failure explicitly. The driver always includes a full-frame tx buffer sized for the panel’s packed wire format, not raw pixels.
