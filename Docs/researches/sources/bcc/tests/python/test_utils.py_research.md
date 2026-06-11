# Research: sources/bcc/tests/python/test_utils.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_utils.py`
- Purpose: small unit test for generic Python utilities in `bcc.utils`.
- Important symbols/configuration: `get_online_cpus()` vs `multiprocessing.cpu_count()`; `detect_language(candidates, os.getpid())`.
- Dependencies: `bcc.utils`, `multiprocessing`, `os`.
- Integration role: sanity-checks non-BPF helper functions used by tools and bindings.
- Risks: assumes every CPU is online and that language detection classifies the current process as `"python"`.
- Study notes: very lightweight; mainly guards utility API existence/basic behavior.
