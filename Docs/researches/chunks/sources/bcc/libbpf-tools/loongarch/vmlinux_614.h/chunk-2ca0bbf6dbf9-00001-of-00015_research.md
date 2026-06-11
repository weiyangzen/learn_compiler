**`sources/bcc/libbpf-tools/loongarch/vmlinux_614.h` (partial chunk)**

**Purpose**
This is a generated kernel ABI description header for LoongArch BPF/libbpf tooling. In this chunk it acts mainly as a giant constant catalog: anonymous `enum`s, typed `enum`s, and a few compiler-facing macros that let BPF programs compile against kernel-exposed layouts and numeric interfaces without including live kernel headers.

**Important symbols / configuration**
- Header guard: `__VMLINUX_H__`.
- CO-RE support toggle:
  - `#pragma clang attribute push(... preserve_access_index ...)`
  - gated by `BPF_NO_PRESERVE_ACCESS_INDEX`.
- BPF helper annotations:
  - `__ksym` places symbols in `.ksyms`.
  - `__weak` marks weak symbols.
  - `__bpf_fastcall` uses `__attribute__((bpf_fastcall))` when supported.
- The bulk of the file is anonymous enums defining kernel ABI constants across many subsystems:
  - BPF/BTF: `BPF_*`, `BTF_*`, `__ctx_convertBPF_PROG_TYPE_*`
  - netlink/networking: `IFLA_*`, `RTM_*`, `NDA_*`, `ETHTOOL_*`, `XDP_*`, `TCP_*`, `UDP_*`
  - storage/block/filesystems: `AHCI_*`, `ATA_*`, `NVME_*`, `BTRFS_*`, `EXT4_*`, `XFS_*`
  - tracing/IRQ/scheduler/MM: `TRACE_*`, `IRQ_*`, `__SCHED_FEAT_*`, `___GFP_*`
  - audio/codec and platform-specific enums: `ALC*`, `STAC_*`, `SNDRV_*`
- Typed enums also appear for imported library/kernel internals, e.g. `BIT_DStream_status`, `ZSTD_*`, `EFI_*`, `acpi_*`, `e1000_*`.

**Dependencies**
- Relies on Clang-specific attributes and BPF compilation conventions.
- No visible `#include`s in this chunk; it is effectively self-contained generated C source.
- Semantically depends on matching kernel BTF/UAPI values from the kernel version/arch it was generated from.

**Integration role**
This header is the architecture-specific contract layer for `bcc/libbpf-tools` on LoongArch. BPF programs and supporting userspace code can include it to reference kernel enums/flags/types in a way compatible with libbpf CO-RE and with the target kernel’s BTF-derived definitions.

**Risks**
- Version skew is the main risk: if the running kernel does not match the generated header closely enough, constants may remain numerically correct while behavior or field availability diverges.
- Because this is generated and enormous, edits should not be made manually; regeneration is safer than patching.
- The chunk is only a partial view and ends mid-token, so it is not sufficient to validate the full header’s syntactic completeness or later struct/type definitions.
- Anonymous enums place names in the global namespace; consumers must avoid conflicting identifiers.

**Study notes**
- Treat this file as generated ABI data, not hand-maintained logic.
- For BPF work, the most relevant visible pieces are the `preserve_access_index` setup and the `BPF_*`/`BTF_*` constant families.
- For subsystem-specific tracing tools, search this header for the target family (`NVME_`, `IFLA_`, `ETHTOOL_`, `EXT4_`, etc.) rather than reading sequentially.
- If behavior looks wrong, compare against the kernel/BTF used to generate this file rather than debugging the header as handwritten code.
