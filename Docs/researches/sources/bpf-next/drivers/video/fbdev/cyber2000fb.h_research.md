# Research: sources/bpf-next/drivers/video/fbdev/cyber2000fb.h

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/cyber2000fb.h`
Shared register/bitfield header and external interface for the CyberPro driver family. It defines the MMIO/register map, acceleration command bits, memory controller fields, capture/TV/I2C constants, chip IDs, `struct cyberpro_info`, and the exported extreg helpers. Integration-wise this is effectively the driver’s ABI for auxiliary modules; the most obvious visible risk is `debug_printf()` using `vsprintf()` into a fixed 128-byte buffer when debug logging is enabled.
