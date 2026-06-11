# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/adl.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/adl.c`
- Purpose: Alder Lake platform descriptor file supplying register/bitfield maps to the generic PMC core.
- Important symbols: PFEAR/LTR/LPM/status bit maps, `adl_reg_map`, and `adl_pmc_dev` with suspend/resume hooks from Cannon Lake path.
- Dependencies/integration: consumed by PMC core via `core.h`; mostly static data, no probe logic here.
- Risks/study notes: this file is data-heavy rather than algorithm-heavy; correctness hinges on register-offset/bit-name tables matching hardware because they back debug/status reporting and low-power diagnostics.
