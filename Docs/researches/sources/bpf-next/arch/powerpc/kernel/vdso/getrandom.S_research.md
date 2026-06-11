# Research: sources/bpf-next/arch/powerpc/kernel/vdso/getrandom.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/getrandom.S`
- Purpose: assembly entry wrapper for vDSO `__kernel_getrandom`.
- Important symbols/config: macro `cvdso_call` creates two minimal stack frames, preserves LR and TOC, calls `__c_kernel_getrandom`, then converts negative C return codes into errno-style condition-register signaling.
- Integration/risk/study notes: this wrapper mirrors the gettimeofday wrapper pattern and exists because callers may not have a compliant frame. The stack/TOC save protocol is ABI-sensitive on PPC64.
