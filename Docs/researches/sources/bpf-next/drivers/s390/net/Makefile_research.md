# Research: sources/bpf-next/drivers/s390/net/Makefile

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/net/Makefile`
Purpose: build wiring for s390 network drivers. Important configuration: object aggregation for `ctcm`, `qeth`, `qeth_l2`, `qeth_l3`, and `ism`, each gated by the matching `CONFIG_*`. Dependencies/integration: consumes the Kconfig symbols above and defines which translation units compose each module/built-in object. Risks/study notes: purely build glue; the noteworthy point is that `ctcm` is multi-object while `fsm.o` is linked separately via `obj-$(CONFIG_CTCM)`.
