# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/fib_offload_lib.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/fib_offload_lib.sh`
Library of FIB offload validation routines that poll route JSON for the `"trap"` flag and then exercise many IPv4/IPv6 add/append/replace/delete/replay corner cases using dummy interfaces and optional devlink reloads. The visible portion is focused on route precedence (metric, TOS, prefix length, multipath shape) and replay correctness; treat it as semantic scaffolding for hardware-offload tests rather than a complete executable by itself.
