# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/tags.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/tags.py`
- Purpose: generate wheel compatibility tags for the running interpreter/platform.
- Important symbols: immutable `Tag`; `parse_tag()`; CPython ABI helpers (`_cpython_abis`, `_abi3_applies`); `cpython_tags()`, `generic_tags()`, `compatible_tags()`, `mac_platforms()`, `_linux_platforms()`, `sys_tags()`.
- Dependencies: local `_manylinux`, `_musllinux`; stdlib `platform/struct/subprocess/sysconfig/importlib.machinery`.
- Integration role: central ABI/platform compatibility engine for wheel selection logic.
- Risks: depends on runtime `sysconfig` and platform probes; macOS compatibility logic includes version probing subprocess for SDK quirks; ABI inference from `EXT_SUFFIX` is implementation-sensitive.
- Study notes: tag order is priority order, so consumers must preserve yielded sequence.
