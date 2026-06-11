# Research: sources/bpf-next/drivers/infiniband/ulp/srpt/Makefile

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/srpt/Makefile`
Purpose: Kbuild glue for the SRP target.

Important symbols and configuration:
- `obj-$(CONFIG_INFINIBAND_SRPT) += ib_srpt.o`

Dependencies:
- Purely driven by `CONFIG_INFINIBAND_SRPT`.

Integration role:
- Produces a single module/object from `ib_srpt.c` and its included headers.

Risks:
- None in isolation; all complexity is in source and Kconfig.

Study notes:
- Minimal but confirms there is no multi-object split for SRPT in this subset.
