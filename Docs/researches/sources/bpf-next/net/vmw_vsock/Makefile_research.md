# Research: sources/bpf-next/net/vmw_vsock/Makefile

Source group: `group-004153-87cdd7a542dd`
Grouped report: `Docs/researches/groups/group-004153-87cdd7a542dd_research.md`

## `sources/bpf-next/net/vmw_vsock/Makefile`
- Purpose: Kbuild wiring for the `net/vmw_vsock` subsystem, splitting the AF_VSOCK core, diagnostics, and transport backends behind Kconfig symbols.
- Important configuration:
  - `CONFIG_VSOCKETS` builds the core `vsock.o` aggregate from `af_vsock.o`, `af_vsock_tap.o`, `vsock_addr.o`, plus `vsock_bpf.o` when `CONFIG_BPF_SYSCALL` is enabled.
  - `CONFIG_VSOCKETS_DIAG` builds `vsock_diag.o` from `diag.o`.
  - Transport objects are gated separately: VMCI, virtio, virtio common, Hyper-V, and loopback.
- Dependencies/integration:
  - The core object is intentionally transport-agnostic; transports are loadable peers that register into the core at runtime.
  - `vmw_vsock_virtio_transport.o` and `vmw_vsock_virtio_transport_common.o` are split, so backend-specific queue/device handling and shared virtio protocol logic are separated at build time too.
- Risks:
  - Feature availability is heavily Kconfig-dependent; missing one transport/common symbol can silently remove runtime capabilities.
  - BPF support changes the object composition of `vsock.o`, so ABI/behavior around `sk_prot` can differ by config.
- Study notes:
  - This file is the map of module boundaries: core AF_VSOCK, observability (`diag`), and three transport families.
  - The `*-y` aggregates show which compilation units form each final module object.
