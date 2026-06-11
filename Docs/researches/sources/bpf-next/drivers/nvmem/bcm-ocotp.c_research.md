# Research: sources/bpf-next/drivers/nvmem/bcm-ocotp.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/bcm-ocotp.c`
Purpose: Broadcom OTP controller driver supporting both reads and programming.

Important symbols: low-level command helpers (`set_command`, `set_cpu_address`, `poll_cpu_status`, `enable_ocotp_program`), `bcm_otpc_read()`, and `bcm_otpc_write()`. `otpc_map` / `otpc_map_v2` abstract different row widths and data register layouts.

Dependencies/integration: MMIO-backed platform driver with OF/ACPI match; registers writable NVMEM named `bcm-ocotp`. Reads size from `brcm,ocotp-size` device property.

Risks/study notes: mutable global `bcm_otpc_nvmem_config` is patched in probe, which is standard in old kernel code but not re-entrant-friendly conceptually. Write path does not try to recover if programming enable/disable partially fails; OTP writes are irreversible and row-structured.
