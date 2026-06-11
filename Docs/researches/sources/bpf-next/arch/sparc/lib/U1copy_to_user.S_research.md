# Research: sources/bpf-next/arch/sparc/lib/U1copy_to_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/U1copy_to_user.S`
Store-side UltraSPARC-I/II wrapper, instantiating `U1memcpy.S` as `raw_copy_to_user` with AIUS stores and block stores (`ASI_BLK_AIUS`). It has the same `%asi` validation preamble and exception wrapping strategy as the load-side file. Study note: this family is the baseline raw-copy implementation for older sparc64 CPUs.
