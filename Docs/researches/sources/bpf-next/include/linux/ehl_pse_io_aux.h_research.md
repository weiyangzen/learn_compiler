# Research: sources/bpf-next/include/linux/ehl_pse_io_aux.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/ehl_pse_io_aux.h`
Tiny auxiliary-device description header for Intel Elkhart Lake PSE I/O. It names auxiliary device subfunctions (`EHL_PSE_IO_NAME`, `EHL_PSE_GPIO_NAME`, `EHL_PSE_TIO_NAME`) and defines `struct ehl_pse_io_data` containing an MMIO `resource` and IRQ. Dependency is only `linux/ioport.h`, which matches its role as a lightweight handoff structure between parent and child drivers. Integration is straightforward: parent code packages resources for aux devices, child drivers consume them. Risk is low but ABI-like for in-kernel users: field meaning and names must stay in sync across producer/consumer drivers.
