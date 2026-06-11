# Research: sources/bpf-next/net/ceph/Makefile

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/Makefile`
- Purpose: assembles `libceph.o` from the Ceph common library, messenger, auth, crypto, CRUSH, OSD/monitor, and utility objects.
- Important symbols and deps: `obj-$(CONFIG_CEPH_LIB) += libceph.o`; `libceph-y` shows the link composition and major subsystem boundaries such as `messenger_v1/v2`, `auth_*`, `osd_client/osdmap`, and `crush/*`.
- Integration, risks, study notes: this is the authoritative map of what the Ceph core library contains in this subset; it is useful for understanding which source files participate in the module ABI and init/exit sequencing.
