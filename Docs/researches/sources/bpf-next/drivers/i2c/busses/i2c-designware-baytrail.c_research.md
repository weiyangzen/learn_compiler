# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-baytrail.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-baytrail.c`
- Purpose: probes BayTrail/PUNIT semaphore support and attaches hardware lock callbacks to a DW adapter.
- Important symbols/configuration: ACPI `_SEM` must evaluate nonzero; `iosf_mbi_available()` gates availability; successful probe sets `acquire_lock`, `release_lock`, and `shared_with_punit`.
- Dependencies: ACPI companion object access and IOSF MBI APIs.
- Integration role: small optional lock-support plug-in invoked by the DW platform driver.
- Risks: returns `-EPROBE_DEFER` until IOSF MBI is available; only protects buses explicitly described as shared in ACPI.
