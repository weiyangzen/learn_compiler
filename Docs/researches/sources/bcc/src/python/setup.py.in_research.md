# Research: sources/bcc/src/python/setup.py.in

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/setup.py.in`
- Purpose: setuptools packaging template for the Python `bcc` package.
- Important symbols/configuration: injects `--root $DESTDIR` except for `sdist`; package metadata uses `@REVISION@` version placeholder and installs only the `bcc` package.
- Dependencies: `setuptools`, environment variable `DESTDIR`, configure-time revision substitution.
- Integration role: build/install entrypoint for the Python bindings subset.
- Risks: package list is static (`packages=['bcc']`), so any future subpackages would need explicit maintenance; `DESTDIR` mutation of `sys.argv` is simple but global.
- Study notes: this is a template, not a generated final file; version sync depends on the same substitution path as `version.py.in`.
