# Research: sources/bpf-next/include/uapi/linux/apm_bios.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/apm_bios.h`
- Purpose: APM BIOS legacy userspace interface definitions.
- Important symbols/configuration: `struct apm_bios_info`; power state/event/error/device ID constants; APM capability flags; ioctls `APM_IOC_STANDBY` and `APM_IOC_SUSPEND`.
- Dependencies/integration: old power-management interface via ioctls and event semantics.
- Risks: obsolete subsystem on most systems; numeric constants are BIOS-protocol-facing and not self-describing.
- Study notes: mostly historical compatibility. Relevant only for very old APM-aware tooling.
