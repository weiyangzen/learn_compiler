# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/bpf.json

Source group: `group-004670-ed4ad5159000`
Grouped report: `Docs/researches/groups/group-004670-ed4ad5159000_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/bpf.json`
- Purpose: targeted coverage for the `bpf` classifier in both classic BPF bytecode mode and eBPF object-file mode.
- Important fields/config: cBPF cases pass inline `bytecode '4,...'`; eBPF cases reference `$EBPFDIR/action-ebpf` and a named ELF section (`action-ok` or `action-ko`); setup always creates ingress on `$DEV1`.
- Coverage focus: valid/invalid cBPF bytecode acceptance, valid/invalid eBPF section loading, replace semantics for cBPF programs, delete semantics, and multi-filter listing.
- Dependencies/integration role: bridges tc CLI parsing with the kernel BPF loader/verifier and tc dump formatting; regexes explicitly allow optional `jited` markers and match returned program tags, which makes this file ABI-adjacent compared with the purely syntactic JSON suites.
- Risks and study notes: outcomes depend on external artifacts and verifier behavior (`$EBPFDIR/action-ebpf`, kernel BPF support, JIT state); invalid-object and invalid-bytecode exit codes differ (`1` vs `2`), so this file also documents user-visible error classification, not just success paths.
