# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/packaging/tags.py

Source group: `group-000052-1884c4d185b7`
Grouped report: `Docs/researches/groups/group-000052-1884c4d185b7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/packaging/tags.py`
- Purpose/integration: generates wheel compatibility tags for the running interpreter and platform.
- Key points: main symbols are immutable `Tag`, `parse_tag`, `cpython_tags`, `generic_tags`, `compatible_tags`, platform generators (`mac_platforms`, `_linux_platforms`), and `sys_tags`; Linux paths delegate to `_manylinux` and `_musllinux`. Risks/study notes: correctness is highly platform-dependent, ABI detection uses `sysconfig` and extension suffixes, and ordering is performance-sensitive because downstream tooling treats earlier tags as higher priority.
