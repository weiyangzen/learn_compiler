# Research: sources/bpf-next/drivers/fpga/Kconfig

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/Kconfig`
- Purpose: top-level FPGA subsystem configuration menu controlling the framework, bridge/region layers, device feature list support, vendor drivers, and KUnit tests.
- Important symbols: `menuconfig FPGA` gates the whole directory; notable options include `FPGA_BRIDGE`, `FPGA_REGION`, `OF_FPGA_REGION`, `FPGA_DFL*`, `FPGA_MGR_ZYNQMP_FPGA`, `FPGA_MGR_VERSAL_FPGA`, and vendor-specific managers/bridges.
- Dependencies/config: options express architecture and feature constraints, e.g. `FPGA_MGR_ZYNQMP_FPGA` depends on `ZYNQMP_FIRMWARE` or `COMPILE_TEST`, `FPGA_DFL` selects bridge/region core, and several drivers require `HAS_IOMEM`, `SPI`, `PCI`, or `OF`.
- Integration role: this file defines which objects in `drivers/fpga/Makefile` can build and which subsystem layers are enabled together.
- Risks/study notes: cross-option behavior matters; `select` is used sparingly for hard requirements but many drivers only `depend on` prerequisites, so missing symbols silently remove functionality.
