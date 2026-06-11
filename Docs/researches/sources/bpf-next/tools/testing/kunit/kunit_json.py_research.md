# Research: sources/bpf-next/tools/testing/kunit/kunit_json.py

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/kunit/kunit_json.py`
- Purpose: convert parsed KUnit results into KernelCI-style JSON.
- Important symbols: `Metadata`, `_status_map`, recursive `_get_group_json()`, `get_json_result()`.
- Dependencies/integration: consumes `kunit_parser.Test` trees and is invoked from `kunit.py` when `--json` is set.
- Risks: status mapping is intentionally lossy: anything not explicitly mapped becomes `"FAIL"`, and metadata fields like `lab_name`, `kernel`, `job` are emitted as `None`.
- Study notes: the output root is always renamed to `"KUnit Test Group"`, regardless of the parsed top-level test name.
