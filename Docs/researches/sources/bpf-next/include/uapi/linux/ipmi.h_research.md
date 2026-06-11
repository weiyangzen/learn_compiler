# Research: sources/bpf-next/include/uapi/linux/ipmi.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ipmi.h`
Purpose: full userspace ABI for the Linux IPMI character-device interface. Important symbols: address families (`ipmi_system_interface_addr`, `ipmi_ipmb_addr`, `ipmi_lan_addr`), `ipmi_msg`, request/receive structs, receive-type constants, maintenance-mode constants, and ioctl set `IPMICTL_*`. Dependencies/integration: builds on `ipmi_msgdefs.h` command codes and `<linux/compiler.h>` for `__user`; consumers interact through ioctl-driven message passing rather than read/write. Risks/study notes: many ioctls use user pointers inside nested structs, response routing depends on `msgid`, and address semantics vary by channel/address type, so follow message lifecycles and timeout behavior carefully.
