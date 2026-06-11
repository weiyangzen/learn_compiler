# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ierb.h

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ierb.h`
- Purpose: tiny optional interface for IERB registration.
- Important symbols/configuration: `enetc_ierb_register_pf()` is declared when `CONFIG_FSL_ENETC_IERB` is enabled, otherwise an inline stub returns `-EOPNOTSUPP`.
- Dependencies/integration: used by `enetc_pf.c` so the PF driver can compile regardless of IERB support.
- Risks/study notes: the stub means lack of IERB support is a runtime soft failure, not a build failure.
