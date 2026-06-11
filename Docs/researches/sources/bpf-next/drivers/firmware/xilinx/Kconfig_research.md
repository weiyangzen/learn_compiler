# Research: sources/bpf-next/drivers/firmware/xilinx/Kconfig

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/xilinx/Kconfig`
- Purpose: build-time enablement for Xilinx ZynqMP firmware support.
- Important symbols/config: `CONFIG_ZYNQMP_FIRMWARE` gates the core interface and defaults to `y` on `ARCH_ZYNQMP`; `CONFIG_ZYNQMP_FIRMWARE_DEBUG` enables debugfs PM API injection and depends on both the core driver and `DEBUG_FS`.
- Dependencies/integration: selects `MFD_CORE`; menu is restricted to `ARCH_ZYNQMP`.
- Risks/study notes: debug support is explicitly optional and non-default, which matches the debugfs-only control surface in `zynqmp-debug.c`.
