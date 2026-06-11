# Research: sources/bpf-next/include/uapi/linux/aspeed-p2a-ctrl.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/aspeed-p2a-ctrl.h`
- Purpose: ioctl ABI to configure host access windows into ASPEED BMC memory via P2A.
- Important symbols/configuration: access mode flags `ASPEED_P2A_CTRL_READ_ONLY`/`READWRITE`; `struct aspeed_p2a_ctrl_mapping`; ioctls `SET_WINDOW` and `GET_MEMORY_CONFIG`.
- Dependencies/integration: management/security tooling uses it to grant host read or read/write access to selected BMC physical regions.
- Risks: comments note that once any region is mapped, all regions become readable, so the security model is subtle; read/write unlocks are security-sensitive.
- Study notes: unlike LPC window mapping, this interface is specifically about access permissions for host-to-BMC memory windows.
