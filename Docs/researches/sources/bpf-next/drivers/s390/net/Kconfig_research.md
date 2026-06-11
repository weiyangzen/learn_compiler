# Research: sources/bpf-next/drivers/s390/net/Kconfig

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/net/Kconfig`
Purpose: Kconfig menu for s390 network drivers, unrelated to zcrypt but part of the provided manifest. Important configuration: `CTCM`, `SMSGIUCV`, `SMSGIUCV_EVENT`, `QETH`, `QETH_L2`, `QETH_L3`, `QETH_OSX`, internal `CCWGROUP`, and `ISM`, with dependencies on CCW/IUCV/QDIO/PCI features. Dependencies/integration: drives which objects in `drivers/s390/net/Makefile` are built and whether they are built-in or modular. Risks/study notes: several options default to `y` or `m`, so distribution kernel behavior is policy-heavy here; `QETH_OSX` is explicitly tied to `!HAVE_MARCH_Z15_FEATURES`.
