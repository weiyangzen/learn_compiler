# Research: sources/bcc/tools/funcslower.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/funcslower.py`
- Purpose: emits individual slow-call events for selected kernel or user functions, with optional argument capture and user/kernel stack traces.
- Important symbols/config: `entry_t` stores start time, probe id, optional args, and optional stack IDs; `data_t` is the perf event payload; threshold is compiled into `DURATION_NS`; one synthetic `trace_N` entry function is generated per requested symbol.
- Dependencies/integration: attaches paired kprobe/kretprobe or uprobe/uretprobe for each function; uses `BPF_STACK_TRACE(stacks, 2048)` plus `b.sym`/`b.ksym` to symbolize stacks; supports folded output for flamegraph tooling.
- Risks/study notes: correlation key is `tgid_pid`, so nested calls in the same thread overwrite each other and only innermost calls are reliable; uprobe attachment splits on the first `:` only, so paths or symbols containing `:` are unsupported.
