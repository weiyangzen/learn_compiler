# Research: sources/bpf-next/include/linux/panic_notifier.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/panic_notifier.h`
Purpose: exposes the panic notifier chain. Key items are `panic_notifier_list` and shared `crash_kexec_post_notifiers`; dependencies are notifier and type headers only. Integration role is narrow: subsystems can register panic-time callbacks, typically for logging or crash capture sequencing. Risk/study note: panic notifier execution is inherently fragile context; the header gives no safety guarantees, so consumers must assume extreme restrictions.
