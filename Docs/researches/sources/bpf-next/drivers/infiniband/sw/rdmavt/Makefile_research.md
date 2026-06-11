# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/Makefile

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/Makefile`
Purpose: kernel build file for `rdmavt`.

Important configuration: links `vt.o ah.o cq.o mad.o mcast.o mmap.o mr.o pd.o qp.o rc.o srq.o trace.o` into `rdmavt.o`, and adds `CFLAGS_trace.o = -I$(src)` for trace definitions.

Integration role: reveals the subsystem decomposition and that tracing is a first-class part of the library.

Risks/study notes: this is the best quick map of implemented library areas even though several listed files are not in the provided subset.
