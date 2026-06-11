## `sources/bcc/libbpf-tools/powerpc/vmlinux.h` (chunk 1/12)

**Purpose:** This is a generated kernel type/constant header for PowerPC BPF builds. The opening pragmas and macros set up CO-RE-friendly compilation, and the bulk of the chunk is a flattened dump of kernel enums/typedefs that lets libbpf-based tools compile against kernel ABI-relevant names without pulling normal kernel headers.

**Important symbols/configuration:**
- `#pragma clang attribute push(... preserve_access_index ...)` guarded by `BPF_NO_PRESERVE_ACCESS_INDEX`: enables CO-RE field relocation semantics when compiling with Clang.
- Attribute helpers: `__ksym`, `__weak`, `__bpf_fastcall`.
- Large families of exported constants for:
  - BPF ABI and verifier-facing values: `bpf_cmd`, `bpf_prog_type`, `bpf_attach_type`, `bpf_map_type`, `bpf_func_id`, `bpf_reg_type`, `bpf_return_type`, `BPF_F_*`, `BTF_*`.
  - Kernel subsystems commonly referenced by tracing tools: networking (`IFLA_*`, `RTM_*`, `TCP_*`, `UDP_*`, `NETDEV_*`), block/storage (`ATA_*`, `AHCI_*`, `NVME_*`, `SIL24_*`, `MV_*`), tracing/ftrace (`TRACE_*`, `FTRACE_*`, `TP_ERR_*`), PowerPC/platform-specific firmware and PMU surfaces (`OPAL_*`, `KVMPPC_*`, many `PM_*` counters).
- Typed enums/typedefs visible in this chunk include compression and driver-related ABI types such as `ZSTD_ErrorCode`, `BIT_DStream_status`, `phy_interface_t`, `socket_state`, `e1000_*`, `ext4_iget_flags`, `xfs_lookup_t`.

**Dependencies:** This header depends on Clang attribute support and on the kernel BTF schema it was generated from. It is not a normal handwritten API header; its content reflects a specific kernel/arch BTF snapshot.

**Integration role:** In `libbpf-tools`, `vmlinux.h` is the canonical compile-time view of kernel symbols/types for BPF programs. This PowerPC variant exists so PowerPC-targeted tools can resolve kernel enums, flags, and type names exactly as seen by that architecture’s BTF, which is important for CO-RE and for attaching to tracing/network/storage interfaces.

**Risks:**
- Strongly version-coupled: if the runtime kernel BTF diverges from the generated header, enums/flags/types can drift.
- Architecture-specific: this PowerPC file should not be mixed with another arch’s `vmlinux.h`.
- Generated and enormous: manual edits are brittle and likely to be overwritten.
- Naming collisions/noise are already visible (`___2`, `___3` suffix patterns), which suggests generated disambiguation and makes direct human use error-prone.
- This chunk is constants-heavy; actual struct layouts are likely in later chunks, so ABI understanding is incomplete from this slice alone.

**Study notes:** Treat this file as generated ABI inventory, not business logic. For research, focus on the subsystem slices relevant to the tool being studied:
- BPF/libbpf-facing enums near `bpf_*`, `BPF_*`, `BTF_*`.
- Netlink/network tracing surfaces near `IFLA_*`, `RTM_*`, `TCP_*`, `NETDEV_*`.
- PowerPC-specific observability/platform areas near `OPAL_*`, `KVMPPC_*`, `PM_*`.
Ignore most unrelated constant families unless the target tool touches that subsystem.
