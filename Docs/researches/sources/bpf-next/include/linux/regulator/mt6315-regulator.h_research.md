# Research: sources/bpf-next/include/linux/regulator/mt6315-regulator.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/mt6315-regulator.h`
Purpose: MediaTek MT6315 register/ID definition header for provider drivers. It defines package variants (`MT6315_RP/PP/SP`), four buck IDs, and a focused set of register offsets and protection keys.

Integration/study notes: this is driver-facing silicon metadata rather than generic regulator framework API. The presence of protection keys implies write-unlock sequences in the implementation.
