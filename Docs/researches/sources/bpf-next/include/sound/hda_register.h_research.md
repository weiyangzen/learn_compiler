# Research: sources/bpf-next/include/sound/hda_register.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hda_register.h`
- Register map and bit definitions for Azalia/HD-audio controllers and their extended capabilities.
- Important symbols: `AZX_REG_*` controller/stream offsets, CORB/RIRB bits, capability IDs, multi-link/SPB/GTS/PP/DRSM constants, buffer limits (`AZX_MAX_BDL_ENTRIES`, `AZX_MAX_BUF_SIZE`), and stream-position helpers.
- Dependencies: generic HD-audio stream helpers from `hdaudio.h`, low-level MMIO access, endian helpers.
- Integration role: foundational hardware contract for controller drivers and stream engines.
- Risks/study notes: many registers are generation-specific; comments note historical quirks and spec limits; wrong use of ALT-specific multi-link fields or capability offsets would cause subtle platform-only bugs.
