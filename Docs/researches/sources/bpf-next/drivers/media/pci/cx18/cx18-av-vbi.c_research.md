# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-av-vbi.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-vbi.c`
- Purpose: implements A/V decoder-side VBI setup and decoding for raw and sliced VBI modes.
- Important symbols: `sliced_vbi_did[]` identifies expected ancillary data DID bytes; `struct vbi_anc_data` models the decoder’s ancillary packet layout; `decode_vps()` translates VPS biphase symbols using a lookup table.
- Key functions: `cx18_av_g_sliced_fmt()` reads line-control registers into V4L2 service maps; `cx18_av_s_raw_fmt()` and `cx18_av_s_sliced_fmt()` program output mode and line-selection registers; `cx18_av_decode_vbi_line()` validates ancillary headers, maps SDIDs to V4L2 service types, fixes up field line numbers via `slicer_line_offset`, and does parity/VPS decode checks.
- Dependencies/integration: depends on `cx18_av_std_setup()`, decoder register accessors, V4L2 VBI structs, and `parity8()` from kernel bitops; higher-level ioctl/fileops code uses these helpers to configure capture and parse data.
- Risks/study notes: raw register literals (`0x404`, `0x424`, `0x47f`, etc.) mirror names from the header but are used directly here; PAL/NTSC line ranges are hardcoded and must stay aligned with standard setup; bad ancillary framing silently yields `type=0/line=0`.
