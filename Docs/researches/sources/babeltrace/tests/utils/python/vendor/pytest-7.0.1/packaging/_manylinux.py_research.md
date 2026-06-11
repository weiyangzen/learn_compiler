# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/packaging/_manylinux.py

Source group: `group-000052-1884c4d185b7`
Grouped report: `Docs/researches/groups/group-000052-1884c4d185b7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/packaging/_manylinux.py`
- Purpose/integration: generates Linux wheel platform tags for glibc-based systems, including legacy manylinux aliases and ABI gating.
- Key points: `_ELFFileHeader` parses the running executable to detect architecture/ABI, `_glibc_version_string*` discover glibc, `_is_compatible` consults optional `_manylinux`, and `platform_tags()` emits descending compatibility tags. Depends on ELF parsing, `os.confstr`/`ctypes`, optional `_manylinux`, and is called by `packaging.tags`. Risks/study notes: tag correctness depends on low-level platform detection; `_LAST_GLIBC_MINOR` is a guess-based default for future majors, and bad ELF/glibc detection silently reduces compatibility coverage.
