# Research: sources/bpf-next/include/uapi/linux/if_vlan.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_vlan.h`
- Purpose: VLAN ioctl UAPI.
- Important symbols: `enum vlan_ioctl_cmds`, `enum vlan_flags`, `enum vlan_name_types`, `struct vlan_ioctl_args`.
- Dependencies/integration: intended for socket ioctl use; comments note actual ioctl numbers live in `sockios.h`.
- Risks: ioctl union payload overloads meaning by command; callers must populate `u` and `vlan_qos` correctly. Older ioctl interface coexists with rtnetlink VLAN attrs from `if_link.h`.
- Study notes: mostly administrative/legacy naming and priority mapping control.
