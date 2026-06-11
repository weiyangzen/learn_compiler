# Research: sources/bpftrace/src/util/cpus.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/cpus.cpp`
Reads online/possible CPU ranges from sysfs and computes a verifier-friendly max CPU mask by rounding possible CPU count up to the next power of two minus one. Depends on `util/math.h`. Integration role: supports per-CPU scratch/global variable indexing in generated BPF. Risk: assumes possible CPUs are dense from 0..N, matching Linux boot invariants.
