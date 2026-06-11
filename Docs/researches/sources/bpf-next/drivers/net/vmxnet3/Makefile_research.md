# Research: sources/bpf-next/drivers/net/vmxnet3/Makefile

Source group: `group-002714-58097b6362e6`
Grouped report: `Docs/researches/groups/group-002714-58097b6362e6_research.md`

## `sources/bpf-next/drivers/net/vmxnet3/Makefile`
Purpose: Kbuild fragment for the `vmxnet3` network driver.

Important symbols/configuration:
- `obj-$(CONFIG_VMXNET3) += vmxnet3.o` gates the module/object on kernel config.
- `vmxnet3-objs := vmxnet3_drv.o vmxnet3_ethtool.o vmxnet3_xdp.o` shows the driver is built from a core datapath/control file, ethtool support, and a dedicated XDP implementation unit.

Dependencies:
- Kbuild infrastructure and `CONFIG_VMXNET3`.
- Implies source-level linkage between the three object files into one module.

Integration role:
- Defines the compilation boundary for the VMware NIC driver.
- Signals that XDP support is first-class enough to live in a separate translation unit.

Risks:
- Build composition is simple, but any ABI shared across these objects must stay synchronized through headers like `upt1_defs.h` and `vmxnet3_defs.h`.

Study notes:
- Use this as the entry point for codebase navigation: `vmxnet3_drv.c` likely owns probe/datapath, `vmxnet3_ethtool.c` admin surfaces, `vmxnet3_xdp.c` fast-path/XDP specifics.
