# Research: sources/bpf-next/include/uapi/linux/atm_zatm.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atm_zatm.h`
- Purpose: ZATM driver-specific free-buffer-pool stats/config UAPI.
- Important symbols/configuration: ioctls `ZATM_GETPOOL`, `GETPOOLZ`, `SETPOOL`; `struct zatm_pool_info`, `struct zatm_pool_req`; pool ID constants and timer history size.
- Dependencies/integration: another ATM private-driver extension using `atmif_sioc`.
- Risks: pool numbering has semantic conventions (`OAM`, `AAL0`, `AAL5` base) that callers must preserve.
- Study notes: similar pattern to NICSTAR, but with richer per-pool tuning fields.
