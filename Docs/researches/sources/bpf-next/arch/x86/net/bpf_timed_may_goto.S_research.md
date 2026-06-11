# Research: sources/bpf-next/arch/x86/net/bpf_timed_may_goto.S

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/net/bpf_timed_may_goto.S`
- Purpose: small x86-64 assembly wrapper for `arch_bpf_timed_may_goto`, preserving BPF-visible registers while calling `bpf_check_timed_may_goto`.
- Important symbols/configuration: `CALL_DEPTH_ACCOUNT` integrates with x86 call-depth accounting; `ANNOTATE_NOENDBR` suppresses ENDBR insertion; `%r10` initially carries stack depth and is converted into a pointer relative to `%rbp`.
- Dependencies: external C helper `bpf_check_timed_may_goto`, x86 nospec/call-depth macros, standard kernel symbol/export machinery.
- Integration role: arch helper used by timed may-goto support, bridging JIT-generated calling convention assumptions with a normal kernel C call.
- Risks: this code assumes precise register semantics (`r0-r5` saved/restored, result moved into `r10` for later store). Any calling-convention change in the JIT or helper would break it.
- Study notes: read it together with the x86-64 JIT’s timed-may-goto support flag; the function is intentionally tiny and mostly about preservation/accounting.
