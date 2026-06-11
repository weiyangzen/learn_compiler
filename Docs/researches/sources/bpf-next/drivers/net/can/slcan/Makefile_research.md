# Research: sources/bpf-next/drivers/net/can/slcan/Makefile

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/slcan/Makefile`
- Build glue for the SLCAN line-discipline driver: `CONFIG_CAN_SLCAN` produces one `slcan.o` from `slcan-core.o` and `slcan-ethtool.o`.
- Risks/study notes: object split is purely organizational; feature surface is defined in code, not here.
