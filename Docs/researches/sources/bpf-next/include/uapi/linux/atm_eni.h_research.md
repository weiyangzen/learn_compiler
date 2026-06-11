# Research: sources/bpf-next/include/uapi/linux/atm_eni.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atm_eni.h`
- Purpose: ENI ATM driver-specific ioctl declarations.
- Important symbols/configuration: `struct eni_multipliers`; ioctls `ENI_MEMDUMP` and `ENI_SETMULT`.
- Dependencies/integration: uses generic ATM interface ioctl wrapper `struct atmif_sioc`.
- Risks: private driver ioctls; semantics are not discoverable from types alone.
- Study notes: representative of many ATM per-driver adjunct headers.
