# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe-fmts.h

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe-fmts.h`
- Purpose: shared format database for RP1 CFE/CSI2/FE paths.
- Important symbols: `formats[]` entries map V4L2 fourccs to media-bus codes, bit depth, CSI-2 datatype (`csi_dt`), FE eligibility flags, and optional remaps to 16-bit or PiSP-compressed outputs.
- Dependencies: `cfe.h` flags/remap indexes and MIPI CSI-2 datatype definitions.
- Integration role: used for V4L2 format enumeration, link validation, routing, CSI-2 datatype lookup, and FE compressed/remapped format selection.
- Risks/study notes: some entries have `csi_dt == 0` and are therefore not suitable for CSI-2 datatype fallback logic. The remap arrays are central to understanding how raw packed sensor formats become FE-friendly 16-bit or compressed formats.
