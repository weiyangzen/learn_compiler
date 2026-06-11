# Research: sources/bpf-next/drivers/platform/x86/intel/punit_ipc.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/punit_ipc.c`
Provides a platform-driver-backed singleton interface to Intel P-Unit mailbox IPC, mapping required/optional BARs, optionally using an IRQ completion path, and exporting `intel_punit_ipc_command()` for BIOS/GT/ISP mailbox transactions. Important symbols are the register offsets/bitfields, `IPC_DEV`, `intel_punit_ipc_check_status()`, and ACPI ID `INT34D4`; this is a foundational dependency for older telemetry and other P-Unit clients. Risks/study notes: global `punit_ipcdev` means one-device assumptions are baked in, callers assume probe has happened, and timeout/error handling is coarse `-ETIMEDOUT`/`-EIO`.
