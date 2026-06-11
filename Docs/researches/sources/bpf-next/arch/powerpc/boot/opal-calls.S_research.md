# Research: sources/bpf-next/arch/powerpc/boot/opal-calls.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/opal-calls.S`
Purpose: PowerNV OPAL call and kernel-entry assembly glue. Key symbols: `opal_kentry`, `opal_call`, `OPAL_CALL(...)` wrappers for console/poll/flush, endian fixup on return. Dependencies: OPAL API token header, PPC64 hypervisor return registers, global `opal` struct. Role: restores OPAL base/entry before kernel handoff and provides callable wrappers for early OPAL console I/O. Risks/study: endianness switching via `HSRR` is delicate and PPC64-specific.
