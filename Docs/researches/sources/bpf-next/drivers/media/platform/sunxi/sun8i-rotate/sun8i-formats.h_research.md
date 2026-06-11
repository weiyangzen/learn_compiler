# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i-formats.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i-formats.h`
Declares rotation format metadata and helpers. Important symbols: `ROTATE_FLAG_YUV`, `ROTATE_FLAG_OUTPUT`, `struct rotate_format` with per-plane bpp/subsampling/flags, and lookup/enumeration prototypes. Integration role: format ABI shared by ioctl handling and hardware programming. Study note: capture/output asymmetry is represented by flags, not separate tables.
