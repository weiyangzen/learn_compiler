# Research: sources/bpf-next/arch/alpha/lib/ev67-strchr.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev67-strchr.S`
- Purpose: EV67 `strchr` using eight-byte parallel comparisons.
- Important symbols/config: replicates search char across a quadword, masks garbage bytes in the first misaligned word, and uses `cttz` to locate the first matching or terminating byte.
- Dependencies/integration/risk: exported string primitive; correctness hinges on distinguishing “matched char” from “hit NUL first” after the combined compare mask is formed.
