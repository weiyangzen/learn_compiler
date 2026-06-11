# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_maven.h

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_maven.h`
Defines the Matrox bit-banged I2C adapter wrapper used by the Maven driver, embedding `struct i2c_adapter`, `i2c_algo_bit_data`, the owning `matrox_fb_info`, and GPIO-like masks. Its integration role is structural rather than behavioral: `maven.c` recovers the parent `matrox_fb_info` via `container_of()` on this layout, so field order and presence matter for ABI within the driver family.
