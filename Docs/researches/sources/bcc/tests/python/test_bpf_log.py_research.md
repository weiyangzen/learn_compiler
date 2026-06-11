# Research: sources/bcc/tests/python/test_bpf_log.py

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_bpf_log.py`
- Purpose: checks verifier-log emission behavior when loading an invalid BPF program.
- Important symbols/config: constructs a deliberately invalid program through repeated null-checked lookups ending in unchecked dereference; stderr is redirected to a temp file.
- Dependencies: `BPF(debug=2|0)`, `tempfile`, `os.dup2`.
- Integration role: ensures relevant verifier text (`"R0 invalid mem access 'map_value_or_null'"`) reaches stderr regardless of debug mode when load fails.
- Risks/study notes: exact verifier wording is kernel-dependent; the test assumes a stable error substring.
