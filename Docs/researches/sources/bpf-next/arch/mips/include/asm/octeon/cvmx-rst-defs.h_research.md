# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-rst-defs.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-rst-defs.h`
Purpose: reset-controller CSR definitions for boot/reset state, delays, PCIe link reset control, interrupt state, power gating, and soft resets. Important symbols: `CVMX_RST_*` address macros and unions such as `cvmx_rst_boot`, `cvmx_rst_ctlx`, `cvmx_rst_delay`, `cvmx_rst_pp_power`, with model-specific variants like `cn70xx`.

Dependencies/integration: pure register-schema header used by reset/bring-up code; addresses are formed with `CVMX_ADD_IO_SEG`. Risks/study notes: many fields are board- or model-sensitive, and several registers control reset sequencing directly, so wrong bitfield interpretation can brick interface bring-up or power management.
