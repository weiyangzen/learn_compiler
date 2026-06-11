# Research: sources/bpf-next/arch/x86/kernel/tls.h

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/tls.h`
- Purpose: private declarations for TLS regset callbacks used within x86 kernel code.
- Important symbols/config: `regset_tls_active`, `regset_tls_get`, `regset_tls_set`.
- Dependencies: `linux/regset.h`.
- Integration role: thin internal header that exposes TLS regset hooks without re-declaring implementation details.
- Risks/study notes: header guard is unusual in that only the `#ifndef` is shown here; visible content is minimal and ABI-neutral.
