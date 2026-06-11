# Research: sources/bpf-next/drivers/usb/typec/ucsi/ucsi_acpi.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_acpi.c`
- **Purpose:** ACPI transport backend for UCSI using a shared memory OpRegion plus `_DSM` read/write methods.
- **Important symbols:** `struct ucsi_acpi`, `_DSM` wrapper `ucsi_acpi_dsm()`, read/poll/control operations, `ucsi_gram_sync_control()` quirk handler, ACPI notify callback, and probe/remove/resume paths.
- **Dependencies:** ACPI platform device framework, DMI quirk matching, core `ucsi.h`.
- **Integration role:** Provides the transport hooks needed by `ucsi_create()` for ACPI-enumerated UCSI implementations. It maps ACPI notifications into `ucsi_notify_common()`.
- **Risks:** The LG Gram quirk is protocol-specific and stateful: after partner source PDO reads, a subsequent bogus connector-change bitmap is scrubbed. This is tightly coupled to known firmware behavior and easy to regress if command flow changes.
- **Study notes:** The backend does almost no protocol logic itself; the only real complexity is the DMI-based `ucsi_gram_ops` override and the `_DSM`-mediated access pattern.
