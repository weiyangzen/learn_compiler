# Research: sources/bpf-next/drivers/usb/c67x00/c67x00-drv.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/c67x00/c67x00-drv.c`
- Purpose: platform/common driver for Cypress C67X00, responsible for memory/IRQ setup, low-level initialization, and per-SIE subdriver probing.
- Important symbols: `c67x00_probe_sie()`, `c67x00_remove_sie()`, `c67x00_irq()`, `c67x00_drv_probe()`, `c67x00_drv_remove()`, `C67X00_SIE_HOST`.
- Dependencies/integration: consumes platform resources and `struct c67x00_platform_data`; initializes HPI and low-level logic, requests the platform IRQ, resets the device, and dispatches each SIE to host-mode probe if configured.
- Risks/study notes: interrupt loop retries up to eight times before warning that status remains pending; only host mode is implemented in this visible subset; resource management is fully manual (`request_mem_region`, `ioremap`, `request_irq`).
