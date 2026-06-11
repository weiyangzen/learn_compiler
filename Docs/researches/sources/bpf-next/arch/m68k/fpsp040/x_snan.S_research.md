# Research: sources/bpf-next/arch/m68k/fpsp040/x_snan.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/x_snan.S`
Handles signaling-NaN exceptions for both move-out and non-move-out cases, converting SNAN payloads into quiet NaN outputs for integer destinations when traps are masked and building busy frames when traps are enabled. It depends on `get_fline`, `mem_write`, `real_snan`, `real_inex`, `reg_dest`, and tag fields like `DTAG`/`ETEMP`; the main risk is the split between destination/source NaN priority and the byte/word/long writeback logic that manually slices mantissa bits.
