# Research: sources/bpf-next/drivers/char/tpm/tpm_infineon.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_infineon.c`
Purpose: older Infineon LPC/MMIO TPM driver using vendor-specific packet framing rather than TIS. Important symbols: global `tpm_dev`, low-level config/data register accessors, transport control enums, WTX handling (`tpm_wtx`, `tpm_wtx_abort`), FIFO cleanup, and PnP probe-time chip configuration. Dependencies/integration: depends on PnP resources, direct port/MMIO register programming, and `tpm_class_ops` with bespoke send/recv/status logic. Risks/study notes: global state again prevents multiple instances; the transport is sensitive to WTX/error framing; probe rewrites device IO configuration registers, so resume path must mirror setup exactly.
