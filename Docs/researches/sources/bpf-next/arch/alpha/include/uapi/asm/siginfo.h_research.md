# Research: sources/bpf-next/arch/alpha/include/uapi/asm/siginfo.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/siginfo.h`
- Purpose: Alpha simply re-exports `asm-generic/siginfo.h`.
- Dependencies/integration/risk/study notes: no arch-local content beyond the include guard, so signal-info semantics are inherited wholesale. Study note: this file matters mainly because it confirms Alpha did not carry a divergent `siginfo_t` ABI here.
