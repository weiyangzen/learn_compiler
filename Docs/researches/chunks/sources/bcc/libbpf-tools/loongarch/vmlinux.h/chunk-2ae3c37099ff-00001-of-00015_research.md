## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

Purpose: this is a generated kernel type/constant mirror for LoongArch BPF tooling. In the visible chunk it serves mainly as an ABI header: it exposes kernel enum values and typedef-enums so libbpf-based programs can compile against kernel BTF/CO-RE metadata without pulling in normal kernel headers.

Important symbols/configuration:
- `__VMLINUX_H__` header guard.
- `#pragma clang attribute push (__attribute__((preserve_access_index)), apply_to = record)` gated by `BPF_NO_PRESERVE_ACCESS_INDEX`; this is the key CO-RE setting that preserves field-access metadata for BPF relocations.
- Helper attribute macros:
  - `__ksym` for `.ksyms`
  - `__weak`
  - `__bpf_fastcall` when the compiler supports it
- The chunk is dominated by thousands of enum constants spanning kernel subsystems: BPF/BTF, ACPI, AHCI/ATA/NVMe, netlink/rtnetlink, XDP/XFRM, filesystems (`btrfs`, `ext4`, `xfs`), audio/HDA, ethtool, NFS/RPC, IRQ/MM, io_uring, TLS, SFP, e1000, ZSTD, EFI, etc.
- Visible typed enums such as `BIT_DStream_status`, `EFI_PCI_IO_PROTOCOL_WIDTH`, `ZSTD_ErrorCode`, `ZSTD_cParameter`, `acpi_execute_type`, and many others indicate that this header carries not just raw constants but named enum types expected by generated BTF-derived C.

Dependencies:
- Clang-specific attributes and libbpf CO-RE expectations.
- Kernel BTF-derived layout/content; the file is effectively downstream of a specific kernel’s `vmlinux` type info.
- BPF-side code that includes this header for symbol/type resolution.

Integration role:
- This header is the contract layer between `bcc/libbpf-tools` BPF sources and the target LoongArch kernel ABI.
- Numeric enum stability matters here more than human readability: BPF programs, helpers, netlink message parsing, and subsystem-specific tracing logic may depend on exact values.
- The visible content suggests this file is reused broadly across many tools rather than tailored to one subsystem.

Risks:
- Strong kernel-version coupling: regenerated headers can silently change enum presence/values, affecting probe behavior or compile compatibility.
- Very large generated surface area increases noise and review difficulty; most constants are unrelated to any one tool.
- Aliased/repeated values are common here and intentional, but they can confuse manual consumers.
- The chunk is partial and ends mid-enum, so the visible view is not self-contained; matching `#pragma ... pop`, structs, and other types may appear later and are not visible here.

Study notes:
- Treat this as generated ABI data, not hand-maintained logic.
- For understanding a specific tool, search for the exact enum/type names it uses rather than reading this file linearly.
- The most operationally important visible piece is the CO-RE setup at the top; the rest is reference data for compilation and relocation.
