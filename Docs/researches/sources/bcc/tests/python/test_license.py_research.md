# Research: sources/bcc/tests/python/test_license.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_license.py`
- Purpose: checks BPF license declaration handling and helper restrictions.
- Important symbols/configuration: `gpl_only_text` uses GPL-only helper path (`perf_submit` / `bpf_ktime_get_ns` combo under BCC expectations); `license()` emits `#define BPF_LICENSE ...`; several `expectedFailure` tests cover unsupported/incorrect declaration routes.
- Dependencies: `bcc.BPF`, kprobe attach/detach on `read` syscall.
- Integration role: ensures license text embedded in source, rather than CFLAGS, is interpreted correctly by BCC/kernel loader.
- Risks: semantic boundary between GPL-compatible and proprietary behavior is kernel/helper dependent. The expected-failure cases encode current limitations rather than desired success.
- Study notes: this file is mostly about loader metadata, not runtime logic.
