# Research: sources/bpf-next/security/selinux/netlink.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/netlink.c`
Purpose: implements SELinux-specific netlink event notifications, currently for enforcing-mode changes and policy reloads.

Important symbols/configuration: `selnl` is a global kernel netlink socket created on `NETLINK_SELINUX`; `selnl_msglen()` and `selnl_add_payload()` encode fixed message bodies for `SELNL_MSG_SETENFORCE` and `SELNL_MSG_POLICYLOAD`; broadcasts go to `SELNLGRP_AVC`.

Dependencies/integration: uses kernel netlink APIs and SELinux netlink UAPI structs; `selnl_notify_setenforce()` and `selnl_notify_policyload()` are invoked from policy/enforcement update paths such as selinuxfs writes.

Risks/study notes: unsupported message types hit `BUG()`, so enum/table drift is fatal; allocation failure only logs OOM and drops the notification; `sel_netlink_init()` panics if the socket cannot be created.
