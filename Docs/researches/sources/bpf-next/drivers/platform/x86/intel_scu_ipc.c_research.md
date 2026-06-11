# Research: sources/bpf-next/drivers/platform/x86/intel_scu_ipc.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel_scu_ipc.c`
Purpose: core Intel SCU IPC provider implementing register-level IPC messaging, exported client APIs, managed/unmanaged registration, and optional IRQ-backed completion for a single global SCU IPC instance. Important symbols: `intel_scu_ipc_dev`, global `ipcdev`, `ipclock`, low-level helpers (`ipc_command`, buffer accessors, `busy_loop`, `ipc_wait_for_interrupt`), exported read/write/update/command APIs, and registration entrypoints `__intel_scu_ipc_register()` / `intel_scu_ipc_unregister()`. Dependencies/integration: builds a class device `intel_scu_ipc`, maps BAR memory from a parent PCI/platform driver, exposes module-refcount-safe `*_dev_get()/put()` accessors to consumers, and uses either polling or IRQ completion depending on platform data. Risks/study notes: the design is strictly single-instance; all transactions serialize on `ipclock`; `pwr_reg_rdwr()` packs fixed-size command buffers and assumes hardware limits (notably the “5 items” client-facing limit from the exported helpers).
