# Research: sources/bpf-next/arch/mips/math-emu/dp_tlong.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_tlong.c`
Purpose: converts double precision to signed 64-bit integer. Logic parallels `dp_tint.c` but with 64-bit range checks and the `INT64_MIN` corner case. Risk: shifting/rounding paths are delicate because `xe` may be negative and 64-bit shift edge cases are explicitly worked around.
