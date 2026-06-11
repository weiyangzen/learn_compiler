# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-disp.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-disp.c`
- Purpose: configures video input/output/display and motion-detection regions for SOLO6x10 devices.
- Important symbols/configuration:
  - `solo_vin_config()` sets input timing, active regions, progressive settings, page buffering, and playback dimensions based on NTSC/PAL.
  - `solo_vout_config()` sets output timing, border/background colors, OSD cursor defaults, and enables supported channels.
  - Motion detection layout constants define threshold and flag areas in SDRAM.
  - `solo_dma_vin_region()` writes repeated 16-bit values into device SDRAM via P2M DMA.
  - `solo_set_motion_threshold()` / `solo_set_motion_block()` update per-channel threshold tables.
  - `solo_motion_config()` clears flag/cache tables and initializes default thresholds and motion registers.
- Dependencies:
  - Register macros and P2M DMA helper from the SOLO core.
- Integration role:
  - Establishes display path memory layout and motion-detection working areas used by other capture/encoding subsystems.
- Risks:
  - Comments acknowledge a “mystery 8k block” in motion memory layout, indicating partial reverse engineering.
  - Several geometry/timing values are hard-coded magic numbers.
- Study notes:
  - Pair with SDRAM layout macros from the missing `solo6x10.h`; many addresses here are derived from that memory map.
