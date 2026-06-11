# Research: sources/bpf-next/include/uapi/linux/fpga-dfl.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fpga-dfl.h`
- Purpose: UAPI for DFL-based FPGA device management, split across common, AFU/port, and FME ioctls.
- Important symbols: API/version constants, ioctl ranges (`DFL_FPGA_BASE`, `DFL_PORT_BASE`, `DFL_FME_BASE`), info/region/DMA/IRQ structs, and ioctls such as `DFL_FPGA_PORT_RESET`, `PORT_GET_INFO`, `PORT_DMA_MAP`, `FME_PORT_PR`.
- Dependencies/integration/risk: ioctl structs follow an extensible `argsz`/`flags` pattern similar to VFIO, which is the key ABI design choice. Risk areas are eventfd-based IRQ arrays and page-aligned DMA mapping assumptions.
