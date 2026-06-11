# Research: sources/bpf-next/drivers/net/netdevsim/Makefile

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/netdevsim/Makefile`
- Purpose: build composition for the `netdevsim` driver.
- Important symbols/configuration: `obj-$(CONFIG_NETDEVSIM) += netdevsim.o`; base object list includes `netdev.o dev.o ethtool.o fib.o bus.o health.o hwstats.o udp_tunnels.o tc.o`; optional objects are gated by `CONFIG_BPF_SYSCALL`, `CONFIG_XFRM_OFFLOAD`, `CONFIG_PSAMPLE`, `CONFIG_INET_PSP`, `CONFIG_MACSEC`.
- Dependencies: Kbuild conditional object inclusion determines which simulated subsystems are present in a kernel build.
- Integration role: shows `netdevsim` is a multi-object driver with BPF, IPsec, psample, PSP, and MACsec simulation compiled in only when corresponding kernel features exist.
- Risks: feature coverage in tests can vary materially with config because whole source files disappear behind Kconfig conditions.
- Study notes: for this subset, `bpf.c`, `bus.c`, `dev.c`, and `ethtool.c` are only part of the final linked module.
