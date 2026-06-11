# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_timestamp_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_timestamp_regs.h`
- Auto-generated register offsets for `PSOC_TIMESTAMP`, a simple counter/timestamp block.
- Important symbols: control/status (`CNTCR`, `CNTSR`), current counter low/high (`CNTCVL/U`), base frequency ID (`CNTFID0`), and standard peripheral/component identification registers.
- Integration role: likely used as a free-running timebase for firmware or diagnostics. Risk is low in structure but callers must combine low/high counter halves correctly. Study notes: the sparse map and ARM-style PID/CID registers indicate a standard timer block with minimal device-specific embellishment.
