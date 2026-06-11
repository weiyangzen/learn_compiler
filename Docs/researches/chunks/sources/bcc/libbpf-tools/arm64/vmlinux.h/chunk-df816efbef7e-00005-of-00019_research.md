## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

This chunk is a mid-file slice of a generated `vmlinux.h` for `arm64`, dominated by `enum` definitions copied from kernel BTF/type data. It has no executable logic; its purpose is to give libbpf/BPF programs compile-time visibility into kernel enum names and exact numeric values.

Important visible symbol groups:
- Generic kernel/user ABI enums such as `io_uring_op`, `io_uring_register_op`, `iommu_*`, `net_device_flags`, `netdev_*`, `perf_*`, `pageflags`, `power_supply_*`, `pci_*`, `phy_*`, `nfs_*`, `p9_*`.
- Large SoC/vendor-specific enum blocks for pinmux/pads/register IDs, especially NXP i.MX (`imx8*`, `imx93_*`, `imx_sc_*`), Qualcomm TLMM function tables (`ipq*`, `msm*`, `qcm*`, `qcs*`, `qdu1000_*`), MediaTek PMIC/IRQ/register enums (`mt63*`, `pwrap_*`), and others.
- Size-constrained enums marked with `__attribute__((mode(byte)))`, e.g. some `musb_*` and `netfs_*` trace enums, which matters for layout fidelity.
- Generator-resolved collision names like `___2`, `___3`, etc. These are a strong sign this file is auto-emitted rather than hand-maintained.

Dependencies and integration role:
- Depends on the kernel’s BTF/type snapshot used to generate this header.
- Serves BPF/libbpf tooling by mirroring kernel-visible constants so eBPF C sources can reference kernel enums without local redefinition.
- The arm64 path implies this snapshot is architecture-specific; consumers should not assume it matches x86 or a different kernel build.

Risks:
- Kernel drift is the main risk: enum membership and numeric values can change across kernel versions, so tools built against this header may silently mismatch a different runtime kernel.
- Suffixed duplicate names (`___2`, etc.) are mechanically correct for generation, but they are poor human-facing APIs and easy to misuse in hand-written code.
- Many values are ABI-significant bitmasks or opcodes (`io_uring`, `perf`, `netdev`, `NFS`, PCI/PMIC register IDs); changing or copying them outside this generated context is error-prone.
- Vendor pin/function tables are especially brittle because they encode board/SoC-specific numbering, not general semantics.

Study notes:
- Treat this as generated reference data, not as a place to edit or reason about behavior.
- For research, group enums by subsystem: tracing/runtime ABI (`io_uring`, `perf`), networking (`netdev`, `nf_*`), storage/filesystems (`nand_*`, `nfs_*`, `p9_*`), power/PMIC (`power_supply_*`, `mt63*`, `max*`), SoC pinctrl/firmware (`imx*`, `msm*`, `qcom_*`).
- When investigating a BPF tool failure, verify the target enum against the running kernel’s BTF or regenerated `vmlinux.h`, especially if the tool relies on exact numeric constants rather than field existence.
