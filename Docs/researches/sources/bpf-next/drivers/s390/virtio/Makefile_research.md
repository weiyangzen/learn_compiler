# Research: sources/bpf-next/drivers/s390/virtio/Makefile

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/s390/virtio/Makefile`
- Purpose: build glue for s390 virtio transport.
- Important configuration: `obj-$(CONFIG_S390_GUEST) += virtio_ccw.o`.
- Dependencies: only built when `CONFIG_S390_GUEST` is enabled.
- Integration role: includes the ccw-based virtio transport in guest builds.
- Risks: none in logic; build visibility is entirely Kconfig-driven.
- Study notes: single-object directory, so all transport functionality lives in `virtio_ccw.c`.
