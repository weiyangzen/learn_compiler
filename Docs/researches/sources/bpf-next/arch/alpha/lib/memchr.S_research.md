# Research: sources/bpf-next/arch/alpha/lib/memchr.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/memchr.S`
- Purpose: generic assembly `memchr`, originally from glibc, adapted/exported for the kernel.
- Important symbols/config: same broad algorithm as EV6 version: replicate byte, aligned quadword scan with `cmpbge`, binary-search final-byte index from the match mask.
- Dependencies/integration/risk: exported helper with looser scheduling than EV6 code; correctness constraint about not touching beyond the minimum necessary quadwords is explicitly documented.
