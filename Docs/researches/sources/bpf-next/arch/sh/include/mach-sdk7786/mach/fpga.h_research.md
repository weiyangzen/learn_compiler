# Research: sources/bpf-next/arch/sh/include/mach-sdk7786/mach/fpga.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-sdk7786/mach/fpga.h`
Comprehensive SDK7786 FPGA register map with bit definitions, exported base pointer/init hooks, and inline `fpga_read_reg()`/`fpga_write_reg()` helpers. It depends on `linux/io.h`, `bitops.h`, and a runtime-mapped `sdk7786_fpga_base`; this is the main internal ABI for board NMI, PCIe, power, I2C, and interrupt routing logic.
