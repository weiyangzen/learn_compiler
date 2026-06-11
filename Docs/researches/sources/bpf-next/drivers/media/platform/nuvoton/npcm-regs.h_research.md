# Research: sources/bpf-next/drivers/media/platform/nuvoton/npcm-regs.h

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/nuvoton/npcm-regs.h`
Register definition header for the NPCM video subsystem: VCD capture/diff registers, ECE compression registers, GCR reset/control bits, and GFXI timing/PLL state registers. Important constants include capture limits (`VCD_FB_SIZE`, `VCD_TIMEOUT_US`), tile geometry (`ECE_TILE_W/H`), and bitfields for resolution, FIFO state, command modes, line pitch, and encoded-rectangle offset. Integration role: `npcm-video.c` uses this header as the only hardware programming map for capture, diff detection, and hextile encoding. Study note: visible register naming makes it clear the driver reads live display timing from GFXI and uses VCD diff tables plus ECE tile output to build higher-level rectangle metadata.
