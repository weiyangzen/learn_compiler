# Research: sources/bpf-next/drivers/media/pci/zoran/zoran_device.c

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/zoran_device.c`
- Purpose: low-level hardware control for the ZR36057/36067 controller: GPIO, guest-bus “post office” access, raw capture setup, JPEG engine programming, DMA ring feed/reap, IRQ handling, PCI bus mastering, and hardware reset/init.
- Important symbols/config: `GPIO()`, `post_office_{wait,write,read}()`, `jpeg_codec_sleep/reset()`, `zr36057_set_memgrab()`, `zr36057_enable_jpg()`, `zoran_feed_stat_com()`, `zoran_reap_stat_com()`, `zoran_irq()`, `zr36057_restart()`; module param `lml33dpath` alters LML33 routing behavior.
- Dependencies/integration: uses board wiring from `struct card_info`, timing from `zr->timing`, codec/VFE callbacks through `struct videocodec`, and buffer state from vb2 queues managed in `zoran_driver.c`.
- Risks: `post_office_wait()` has a TODO and can spin indefinitely; JPEG/raw streaming requires precise sequencing of controller, codec, and decoder/encoder subdevices; queue/DMA state is shared between IRQ and userspace paths under spinlocks and manual counters.
- Study notes: `zoran_feed_stat_com()` and `zoran_reap_stat_com()` are the core of compressed streaming; raw capture instead uses `zr_set_buf()` plus VSync-triggered IRQ completion.
