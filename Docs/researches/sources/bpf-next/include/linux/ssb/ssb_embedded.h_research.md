# Research: sources/bpf-next/include/linux/ssb/ssb_embedded.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssb/ssb_embedded.h`
- Purpose / key symbols / deps: narrow embedded-SoC SSB helper API. Declares generic watchdog and GPIO operations on `struct ssb_bus`.
- Integration / risks / study notes: it is an abstraction layer over chipcommon/extif/gpio-core details for embedded users. Semantics are entirely delegated; study together with chipcommon/extif implementations.
