# Research: sources/bpf-next/include/uapi/video/edid.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/video/edid.h`
Purpose: minimal UAPI wrapper for passing raw 128-byte EDID blocks. Very small ABI surface: `struct edid_info { unsigned char dummy[128]; }`; risk is intentionally opaque naming, so meaning comes entirely from higher-level EDID consumers.
