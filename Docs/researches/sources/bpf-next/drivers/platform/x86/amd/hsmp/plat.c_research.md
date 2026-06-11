# Research: sources/bpf-next/drivers/platform/x86/amd/hsmp/plat.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/plat.c`
- Purpose: legacy non-ACPI HSMP frontend using SMN/PCI mailbox access and a synthetic platform device.
- Key symbols/config: fixed SMN offsets (`SMN_HSMP_*`), special `SMN_HSMP_MSG_ID_F1A_M0H` handling for family 0x1A model <= 0x0F, static sysfs bin-attribute groups `socket0`..`socket7` for metrics tables.
- Dependencies/integration: uses `amd_smn_hsmp_rdwr()`, `amd_num_nodes()` for socket count, shared helpers from `hsmp.c`, and auto-registers via `device_initcall`.
- Risks/study notes: platform path is explicitly for backward compatibility and exits early if ACPI HSMP is present; max-socket sysfs layout is compile-time-fixed to 8; global `hsmp_pdev` state again means one driver instance controls all sockets.
