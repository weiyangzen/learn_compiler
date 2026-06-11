# Research: sources/bpf-next/drivers/crypto/ccp/hsti.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/hsti.c`
- Purpose: exposes PSP security attributes through sysfs and, when needed, populates them via a platform-access HSTI query.
- Important symbols: `security_attribute_show()` macro generates readonly sysfs attributes backed by `psp->capability` bitfields; `psp_security_attr_group` gates visibility on `security_reporting`; `psp_populate_hsti()` issues `PSP_CMD_HSTI_QUERY` and ORs returned bits into `capability.raw`.
- Dependencies/integration: depends on `struct psp_device`, `psp_send_platform_access_msg()`, and the capability bitfield layout in `psp-dev.h`. `psp_init_hsti()` is called during PSP init after platform access is available.
- Risks: raw bit insertion uses `PSP_CAPABILITY_PSP_SECURITY_OFFSET`; any mismatch with firmware bit layout would silently misreport attributes. Sysfs values are only present when `security_reporting` is set.
- Study notes: useful for understanding how PSP capability bits are extended at runtime, not just read from the hardware feature register.
