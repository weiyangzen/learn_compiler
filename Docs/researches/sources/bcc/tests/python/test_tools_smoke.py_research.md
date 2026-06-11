# Research: sources/bcc/tests/python/test_tools_smoke.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_tools_smoke.py`
- Purpose: broad smoke suite for many installed BCC tools, mostly checking that they start, attach, and exit under timeout.
- Important symbols/configuration: `TOOLS_DIR` fallback; `run_with_duration()` for self-terminating tools; `run_with_int()` for SIGINT/SIGKILL-driven termination; many kernel-version and `mayFail` guards.
- Dependencies: `subprocess`, `/proc/modules`, numerous tools under `tools/`, kernel feature availability.
- Integration role: guards the packaging/CLI surface of the tools collection rather than deep correctness.
- Risks: intentionally shallow; many tests are skipped, empty, or only assert acceptable return codes. `kmod_loaded()` returns after the first line, so module detection is buggy unless the target module is first in `/proc/modules`.
- Study notes: useful inventory of tool entrypoints and their minimum kernel assumptions.
