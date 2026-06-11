# Research: sources/bcc/examples/local_storage/task_storage.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/local_storage/task_storage.py`
- Purpose: demonstrates task local storage across kfunc entry/exit probes.
- Key symbols/config: `BPF_TASK_STORAGE(task_storage_map, __u64)`; `KFUNC_PROBE(inet_listen)` stores `bpf_ktime_get_ns()`, `KRETFUNC_PROBE(inet_listen)` retrieves/deletes it and prints latency.
- Integration/risk/study notes: requires kernels with BTF-enabled kfunc/kretfunc hooks; state lifetime is tied to the current task object, not a socket.
