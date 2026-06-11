# Research: sources/bpf-next/drivers/media/tuners/xc2028-types.h

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/tuners/xc2028-types.h`
- Purpose: internal bitmask taxonomy for XC2028/XC3028 firmware images and extended V4L2 audio-standard flags.
- Important symbols: firmware-type flags (`BASE`, `DTV6`, `FM`, `SCODE`, `HAS_IF`, etc.), grouping masks (`BASE_TYPES`, `DTV_TYPES`, `STD_SPECIFIC_TYPES`, `SCODE_TYPES`), extra audio/SECAM standard macros beyond stock `videodev2.h`.
- Dependencies: assumes inclusion near V4L2 standard constants.
- Integration role: shared by `xc2028.c` and `xc4000.c` to parse multi-image firmware containers and match requested operating modes.
- Risks: header explicitly says internal-only; the added V4L2-style macros are local extensions, not generic kernel ABI.
- Study notes: these flags are the key to understanding firmware selection logic in `seek_firmware()` and `check_firmware()`.
