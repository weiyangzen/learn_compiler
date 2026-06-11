# Research: sources/bcc/tools/lib/ugc.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/lib/ugc.py`
- Purpose: traces GC begin/end probe pairs in several runtimes and emits individual GC duration events with language-specific descriptions.
- Important symbols/config: `Probe` encapsulates begin/end probe names, code fragments to save extra fields, and a Python-side formatter; `gc_event_t` carries generic numeric/string fields reused by different runtimes.
- Dependencies/integration: supports Java, Node, Python, Ruby via USDT; shell wrappers like `javagc.sh`/`nodegc.sh` front this module.
- Risks/study notes: some formatter functions appear to build strings without returning them, which would make descriptions `None`; `probe_index` is never obviously initialized in generated BPF, yet userspace indexes `probes[event.probe_index]`, so this file merits careful runtime verification.
