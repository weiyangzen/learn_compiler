# Research: sources/bpf-next/include/uapi/linux/ptrace.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/ptrace.h`
- Purpose/integration: ptrace request-number registry plus shared structs for siginfo peeking, seccomp metadata, syscall-stop reporting, rseq config, and syscall user dispatch configuration.
- Key symbols/deps: depends on `linux/types.h` and ends with `asm/ptrace.h`; defines classic `PTRACE_*` requests, option bits/events, `struct ptrace_peeksiginfo_args`, `seccomp_metadata`, `ptrace_syscall_info`, `ptrace_rseq_configuration`, `ptrace_sud_config`.
- Risks/study notes: some semantics depend on arch regsets and `NT_*` note types not defined here; the syscall-info union is op-dependent and partially sparse, so tools must branch on `op` before reading members.
