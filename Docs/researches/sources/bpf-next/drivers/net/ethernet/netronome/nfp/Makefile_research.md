# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/Makefile

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/Makefile`
Purpose: Kbuild composition file for `nfp.ko`, listing core objects and conditionally included feature modules.

Important symbols/configuration:
- `nfp-objs` aggregates core CPP/NSP infrastructure, datapath variants (`nfd3`, `nfdk`), common netdev pieces, representor/SR-IOV support, and NIC app code.
- Conditional additions:
  - `CONFIG_TLS_DEVICE` adds `crypto/tls.o`.
  - `CONFIG_NFP_APP_FLOWER` adds TC flower offload objects.
  - `CONFIG_BPF_SYSCALL` adds BPF offload/JIT objects.
  - `CONFIG_NFP_APP_ABM_NIC` adds `abm/*.o`.
  - `CONFIG_NFP_NET_IPSEC`, `CONFIG_NFP_DEBUG`, `CONFIG_DCB` add optional crypto/debug/DCB objects.

Dependencies:
- Mirrors the feature flags from Kconfig and internal directory layout.

Integration role:
- Defines the link-time shape of the monolithic `nfp` driver, making ABM and other apps plug into one module.

Risks:
- Inclusion order matters for symbol resolution only indirectly, but object list documents subsystem boundaries.
- ABM support is not a separate module; it is linked into `nfp.ko` when enabled.

Study notes:
- Useful map for navigating the large NFP tree: core (`nfpcore`), datapaths (`nfd3`, `nfdk`), apps (`flower`, `bpf`, `abm`, `nic`), and common netdev code.
