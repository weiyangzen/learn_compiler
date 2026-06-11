# Research: sources/bpf-next/drivers/acpi/apei/ghes-nvidia.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/apei/ghes-nvidia.c`
- Purpose: vendor-specific GHES notifier for NVIDIA CPER sections identified by a custom section GUID.
- Important symbols: `nvidia_sec_guid`, `struct cper_sec_nvidia`, `nvidia_ghes_notify()`, `nvidia_ghes_print_error()`, ACPI match table `"NVDA2012"`, driver `"nvidia-ghes"`.
- Dependencies: GHES vendor notifier API (`devm_ghes_register_vendor_record_notifier()`), ACPI HEST generic data helpers, GUID import/compare helpers, platform-driver plumbing.
- Integration role: registers a notifier during probe; when GHES defers a non-standard CPER section with the NVIDIA GUID, this driver logs the vendor payload fields and register dump.
- Risks: payload parsing assumes the fixed header exists and then separately bounds-checks the trailing `regs[]` array via `struct_size()`. Logging is best-effort only; no recovery action is attempted.
- Study notes: severity is derived from the GHES notifier event number, not from the vendor section’s internal `severity` byte, which is only printed.
