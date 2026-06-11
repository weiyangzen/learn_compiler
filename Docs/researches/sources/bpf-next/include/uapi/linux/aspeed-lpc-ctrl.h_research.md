# Research: sources/bpf-next/include/uapi/linux/aspeed-lpc-ctrl.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/aspeed-lpc-ctrl.h`
- Purpose: ioctl ABI to map host LPC windows onto BMC flash or memory resources.
- Important symbols/configuration: window type constants, `struct aspeed_lpc_ctrl_mapping` with window type/id, host LPC address, BMC offset, size, and flags; ioctls `ASPEED_LPC_CTRL_IOCTL_GET_SIZE` and `MAP`.
- Dependencies/integration: host/BMC management tooling uses this to expose BMC resources over LPC.
- Risks: strict alignment/power-of-two constraints are documented but not encoded in types; wrong mapping parameters can expose unintended host-visible memory ranges.
- Study notes: the header is small, but the semantics are hardware-mapping sensitive.
