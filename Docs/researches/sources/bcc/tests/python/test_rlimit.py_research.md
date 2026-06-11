# Research: sources/bcc/tests/python/test_rlimit.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_rlimit.py`
- Purpose: validates optional RLIMIT_MEMLOCK raising during BPF object creation on pre-5.11 kernels.
- Important symbols/configuration: `allow_rlimit=False/True`; large `BPF_HASH(unused, ..., 65536)` to force memlock pressure.
- Dependencies: `bcc.BPF`, `resource`, kernel version check inverted because newer kernels account map memory to memcg instead.
- Integration role: covers loader-side resource-limit behavior rather than program behavior.
- Risks: process-global rlimit mutation can leak if the test aborts before reset. Kernel behavior changed materially after 5.11, hence the class-level skip.
- Study notes: useful when diagnosing why BPF load succeeds locally but fails under constrained CI.
