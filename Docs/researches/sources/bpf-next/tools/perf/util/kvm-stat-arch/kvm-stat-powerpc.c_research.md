# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-powerpc.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-powerpc.c`
PowerPC KVM stat backend supporting both VM exits and hypercall timing. It dynamically verifies Book3S HV tracepoints via `parse_events()`, populates the active tracepoint array, sets exit-reason tables, and defines separate `kvm_events_ops` for `vmexit` and `hcall`. It also injects a default `trace_imc/trace_cycles/` event when the user did not specify `-e`, avoiding misleading default PMU sampling for guests on PowerPC. Dependencies span parse-options, event parsing, PMU discovery, and PowerPC-specific reason tables. Risks: dynamic setup leaks the temporary `evlist` in the visible code path, tracepoint availability is all-or-nothing, and argv mutation with `strdup` shifts lifetime responsibility to callers.
