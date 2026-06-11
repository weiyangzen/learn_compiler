# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-firmware.c

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-firmware.c`
Purpose: firmware image loading, stop/start sequencing, mailbox discovery, decoder bootstrap MPEG injection, version reporting, and health-check/restart logic.

Important symbols/configuration:
- Firmware filenames/sizes: encoder, decoder, and `v4l-cx2341x-init.mpg`.
- `load_fw_direct`: synchronous request/load/size-check copy into device memory.
- `ivtv_halt_firmware`: ordered shutdown/reset of firmware processors and SDRAM refresh/precharge state.
- `ivtv_firmware_init`: halt, reload images, re-enable SPU/VPU, locate mailbox magic cookie, ping firmware, and run YUV filter check for decoder cards.
- `ivtv_init_mpeg_decoder`: sets decoder source parameters, starts playback, DMA-loads init MPEG, then stops playback.
- `ivtv_firmware_check`: pings encoder/decoder, performs audio liveness heuristics, and can restart firmware if idle.
- `ivtv_firmware_restart`: reload path that restores standards, decoder init, framebuffer/OSD state, and output routing.

Dependencies/integration:
- Heavily tied to mailbox commands, MMIO register definitions, YUV, routing, and driver state in `struct ivtv`.
- Invoked on first open, on health checks during open, and during remove/halt.

Risks:
- Firmware loading depends on exact byte sizes; mismatch is retried but otherwise fatal.
- Health-check logic uses decoder register equality and mailbox ping heuristics, so false positives/negatives are possible.
- Restart is only attempted when idle; active capture/decode failures degrade to `-EIO`.
- Magic-cookie mailbox search assumes firmware memory layout stability.

Study notes:
- This is the lowest-level device bring-up logic after PCI/MMIO mapping.
- The init MPEG file is a notable quirk: decoder startup is not purely command-driven.
