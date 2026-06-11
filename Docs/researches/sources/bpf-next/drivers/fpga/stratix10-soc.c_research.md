# Research: sources/bpf-next/drivers/fpga/stratix10-soc.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/stratix10-soc.c`
- Purpose: FPGA manager driver for Stratix 10 / Agilex SoCs using the privileged Stratix10 service-layer mailbox rather than direct register access.
- Important symbols: `struct s10_priv`, service buffer pool `svc_bufs[]`, callback `s10_receive_callback()`, init/data/status operations `s10_ops_write_init/write/write_complete`, helper `s10_svc_send_msg()`.
- Dependencies: Intel Stratix10 service-layer client API, completions, OF platform population, FPGA manager framework.
- Integration role: Offloads FPGA programming to EL3/firmware services. The driver chunks bitstream data into service-owned buffers and tracks async completion/status bits returned by the service layer.
- Risks: Complex async state handling. Buffer locks use bitlocks and callbacks; logic depends on timely service-layer `BUFFER_DONE` / `COMPLETED` notifications. Timeouts are jiffies-based and can fail if firmware is slow or unresponsive.
- Study notes: This is the least direct manager in the set: the Linux driver is primarily a mailbox client plus buffer scheduler. `s10_init()` also conditionally populates devices under the `svc` DT node before registering the platform driver.
