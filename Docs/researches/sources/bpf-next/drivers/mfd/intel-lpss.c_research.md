# Research: sources/bpf-next/drivers/mfd/intel-lpss.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel-lpss.c`
Purpose: shared Intel LPSS MFD core that interprets LPSS private registers, creates child controllers (I2C/UART/SPI and optional iDMA64), registers clocks, exposes PM QoS latency controls, and handles suspend/resume.  
Important symbols/configuration: `struct intel_lpss`, private register offsets like `LPSS_PRIV_*`, capability decoding in `intel_lpss_assign_devs()`, device creation via `mfd_add_devices()`, divider/gate clock tree setup, and PM ops in `intel_lpss_pm_ops`.  
Dependencies/integration: expects caller-populated `intel_lpss_platform_info` from ACPI/PCI wrappers; integrates with `clk`, `clkdev`, `debugfs`, PM QoS, `ida`, and MFD children named `"i2c_designware"`, `"dw-apb-uart"`, `"pxa2xx-spi"`, and `LPSS_IDMA64_DRIVER_NAME`.  
Risks/study notes: capability register drives child selection, so bad `caps` reads break enumeration; clock tree teardown is manual and error paths matter; suspend logic preserves all private regs but treats UART specially to avoid console-related failures.
