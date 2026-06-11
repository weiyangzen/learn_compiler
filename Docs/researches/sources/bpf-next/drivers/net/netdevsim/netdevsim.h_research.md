# Research: sources/bpf-next/drivers/net/netdevsim/netdevsim.h

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/netdevsim.h`
Central shared header for netdevsim, defining device-wide state, per-feature structs, feature toggles, resource IDs, and cross-module function declarations. Key configuration constants include XDP/IPsec/MACsec limits, UDP tunnel table sizes, and conditional inline stubs gated by config symbols (`CONFIG_BPF_SYSCALL`, `CONFIG_XFRM_OFFLOAD`, `CONFIG_MACSEC`, `CONFIG_INET_PSP`). It integrates every source in the netdevsim subtree by providing `struct netdevsim`, `struct nsim_dev`, `struct nsim_dev_port`, shared debugfs/devlink state, and feature-specific substructures. Study notes: this header is the fastest map of subsystem boundaries and compile-time feature fallbacks; many `.c` files are thin implementations around members declared here.
