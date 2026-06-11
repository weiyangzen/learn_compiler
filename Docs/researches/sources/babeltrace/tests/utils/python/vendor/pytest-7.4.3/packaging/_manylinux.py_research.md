# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_manylinux.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_manylinux.py`
- Purpose: compute manylinux compatibility tags and ABI checks.
- Important symbols: `_parse_elf()` context manager; `_is_linux_armhf()`/`_is_linux_i686()`; glibc detection via `os.confstr` or `ctypes`; `_is_compatible()` honoring optional `_manylinux` module; `platform_tags()`.
- Dependencies: local `_elffile`, stdlib `os/sys/warnings/ctypes` optionally.
- Integration role: `packaging.tags._linux_platforms()` uses it to emit ordered manylinux tags before plain `linux_*`.
- Risks: runtime environment probing is platform-sensitive; `_LAST_GLIBC_MINOR` guesses future major-version minors; subprocess/global libc state can differ from wheel build assumptions.
- Study notes: focus on tag generation order and the `_LEGACY_MANYLINUX_MAP` fallback tags.
