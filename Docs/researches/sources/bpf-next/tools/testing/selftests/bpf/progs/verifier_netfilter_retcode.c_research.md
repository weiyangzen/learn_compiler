# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_netfilter_retcode.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_netfilter_retcode.c`
Minimal netfilter return-code validation. The four programs show that exit values must be known and constrained to `[0,1]`, with tests for unknown, valid `0/1`, and invalid `2`. Integration role is program-type return ABI enforcement.
