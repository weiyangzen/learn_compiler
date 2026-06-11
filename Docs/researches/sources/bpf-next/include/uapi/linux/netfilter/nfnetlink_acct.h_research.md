# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_acct.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_acct.h`
Purpose: accounting object netlink ABI for nfnetlink accounting/quota reporting. Important symbols: `enum nfnl_acct_msg_types`, `nfnl_acct_flags`, `nfnl_acct_type`, nested filter attrs; dependencies are nfnetlink attribute conventions only. Integration role: configures/readbacks named accounting objects used by userspace monitoring and quota logic; risks/study notes: `NFACCT_F_OVERQUOTA` is kernel-only state and should not be treated as a userspace-settable flag.
