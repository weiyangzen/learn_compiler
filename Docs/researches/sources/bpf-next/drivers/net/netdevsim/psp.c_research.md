# Research: sources/bpf-next/drivers/net/netdevsim/psp.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/psp.c`
Provides netdevsim support for the PSP subsystem, including encapsulation/decapsulation simulation on transmit and a driver-facing `psp_dev_ops` implementation. `nsim_do_psp()` validates association ownership, encapsulates, optionally decapsulates on the peer if compatible PSP config exists, otherwise repairs UDP checksum so the packet can continue as normal UDP; stats are maintained with `u64_stats`. Dependencies are PSP core APIs, RCU, socket/network header helpers, and debugfs for re-registration (`psp_rereg`). Risks/study notes: driver-private association data is just a stored `netdevsim *`; re-registration deliberately tears down and recreates the PSP device under lock to stress lifetime handling.
