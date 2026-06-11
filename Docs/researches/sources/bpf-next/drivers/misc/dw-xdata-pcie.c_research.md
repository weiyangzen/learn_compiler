# Research: sources/bpf-next/drivers/misc/dw-xdata-pcie.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/dw-xdata-pcie.c`
- Purpose: PCI misc driver for Synopsys DesignWare xData PCIe traffic generator/performance monitor.
- Important symbols/config:
  - Register layout `struct dw_xdata_regs` mirrors device MMIO block.
  - Sysfs controls `read` and `write`: writing boolean starts/stops traffic, reading reports measured MB/s.
  - `dw_xdata_start()` configures continuous burst mode with `CONTROL_*` bits; `dw_xdata_perf()` samples counters over 100 ms.
  - `dw_xdata_pcie_probe()` enables BAR0, sizes max RD/WR length from PCIe MPS/readrq, programs target endpoint memory address (`BAR0 + 0x8000000`), and registers a misc device.
- Dependencies/integration:
  - Uses PCI core and miscdevice/sysfs; matched on Synopsys vendor/device ID.
- Risks:
  - Rate reporting uses `jiffies` timestamps and hardware counters, so precision is limited by HZ and counter semantics.
  - Continuous traffic is stopped by clearing `BURST_REPEAT`; no broader teardown/reset exists.
  - Device naming/IDA parsing on remove depends on `misc_dev.name` format.
- Study notes: Control plane is intentionally small; hardware semantics are mostly encoded in control-bit macros.
