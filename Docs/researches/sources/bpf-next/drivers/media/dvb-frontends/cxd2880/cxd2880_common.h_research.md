# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_common.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_common.h`
Common base header shared across the CXD2880 stack. It pulls in Linux integer/error/delay/bit/string helpers and declares `cxd2880_convert2s_complement`. This is the lowest-level dependency for most source files in the subset. Study note: the header is intentionally thin; most cross-file coupling happens through higher-level `io` and `tnrdmd` headers.
