# Research: sources/bpf-next/include/sound/soc-acpi-intel-match.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-acpi-intel-match.h`
- Purpose: extern declarations for Intel ASoC ACPI machine-match tables across generations and buses.
- Important symbols/config: exported arrays cover Broadwell through NVL, with separate SoundWire-specific machine tables and a generic HDA machine table.
- Dependencies/integration/risk: this header is a lookup surface used by machine-selection code, not an implementation. Study note: the comment explicitly says these tables are not `const` because fields may be patched at runtime for pdata or machine ops.
