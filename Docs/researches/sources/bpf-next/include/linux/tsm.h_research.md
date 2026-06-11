# Research: sources/bpf-next/include/linux/tsm.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tsm.h`
- Purpose: top-level Trusted Security Module / attestation report interface for confidential-computing guest drivers and optional PCI-facing devices.
- Important symbols/configuration: report input/output caps (`TSM_REPORT_INBLOB_MAX`, `TSM_REPORT_OUTBLOB_MAX`), privilege-level limit, `struct tsm_report_desc`, `struct tsm_report`, attribute enums, `struct tsm_report_ops`, and `struct tsm_dev`.
- Dependencies: sizes, types, UUIDs, device core; optional `pci_tsm_ops` forward declaration.
- Integration role: standardizes report generation and configfs/sysfs-visible report attributes so one backend (`sev-guest`, `tdx-guest`, etc.) can register at a time while optional PCI TSM devices are tracked separately.
- Risks: output blobs can be very large (up to 16 MiB), so allocation/ownership matters; visibility callbacks imply per-backend schema differences; only one report backend is expected, so registration conflicts matter.
- Study notes: `DEFINE_FREE(put_tsm_dev, ...)` provides scoped device-release support; report ops expose both generation behavior and attribute visibility policy.
