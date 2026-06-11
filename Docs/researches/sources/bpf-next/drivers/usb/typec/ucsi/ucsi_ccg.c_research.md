# Research: sources/bpf-next/drivers/usb/typec/ucsi/ucsi_ccg.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_ccg.c`
- **Purpose:** UCSI transport and firmware-management driver for Cypress CCGx Type-C controllers over I2C.
- **Important symbols:** `struct ucsi_ccg`, low-level `ccg_read()/write()`, IRQ path `ccg_irq_handler()`, cached opregion updater `ccg_op_region_update()`, custom `ucsi_ccg_sync_control()`, NVIDIA/duplicate-DP altmode fixups, and the full firmware flashing stack (`ccg_fw_update_needed()`, `do_flash()`, `ccg_cmd_*()`).
- **Dependencies:** I2C, runtime PM, firmware loader, ACPI/OF matching, UCSI core, DP helpers, and CCG register/response protocol defined locally in this file.
- **Integration role:** Acts as both a UCSI backend and a device-management driver. It translates CCG HPI register accesses into UCSI register semantics, caches CCI/MESSAGE_IN under a spinlock, works around vendor firmware quirks, and can update CCG firmware via `.cyacd` images exposed through sysfs.
- **Risks:** This is the most complex backend in the set. Firmware flashing is hard-coded around CCG4 row sizes, signed-image layout, vendor-specific firmware names, and synchronous sleeps. IRQ error paths return raw negative `ret` values from a function typed as `irqreturn_t`, which is suspicious. Altmode remapping for duplicate DP modes and NVIDIA VirtualLink is nontrivial and easy to misread.
- **Study notes:** Separate the file into three subsystems when reading: UCSI transport (`ucsi_ccg_* ops`), device command/response protocol (`ccg_cmd_*`, IRQ/response parsing), and firmware update flow (`do_flash`, `ccg_fw_update`). The duplicate-DP remap logic exists so UCSI core sees a cleaner altmode list than the controller actually reports.
