# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/svnwc.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/svnwc.py`
Purpose: Subversion working-copy path implementation using external `svn` CLI, with status/info/log/property operations.

Important symbols/configuration: `SvnWCCommandPath`, `SvnPathBase`, `SvnAuth`, `RepoCache`, `WCStatus`, `XMLWCStatus`, `InfoSvnWCCommand`, `LogEntry`, and helpers like `fixlocale`, `path_to_fspath`, `url_from_path`, `make_recursive_propdict`. Status parsing supports both XML and plain-text fallbacks.

Dependencies/integration: builds on `common.PathBase` and `py.path.local`, uses `py.process.cmdexec`/`subprocess`, and shares URL/path logic with `svnurl.py`.

Risks/study notes: very CLI-output-dependent, including localized error-message matching; module comments explicitly note cache is not MT-safe; `_check_path` references `string.printable` but no `string` import is visible here, which looks like a latent bug in that helper path; many operations mutate working copy and external state directly.
