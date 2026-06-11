# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/debugging.py

Source group: `group-000057-7e81079a0fa6`
Grouped report: `Docs/researches/groups/group-000057-7e81079a0fa6_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/debugging.py`
Implements interactive debugging integration around PDB. Key pieces are CLI options (`--pdb`, `--pdbcls`, `--trace`), `pytestPDB` as the wrapper/orchestrator around real pdb classes, `PdbInvoke` for post-failure entry, `PdbTrace` for immediate tracing, and helpers like `_enter_pdb`, `_postmortem_traceback`, and `post_mortem`. Dependencies include capture management, terminal writing, reports, exception info, unittest skip handling, and config/plugin hooks (`pytest_enter_pdb`, `pytest_leave_pdb`). Integration role is coordination-heavy: it suspends/resumes capture, prints captured sections and tracebacks, and can replace `pdb.set_trace` process-wide during configured runs. Risks are global monkeypatching of `pdb.set_trace`, capture/debugger interaction complexity, and custom `--pdbcls` import failures.
