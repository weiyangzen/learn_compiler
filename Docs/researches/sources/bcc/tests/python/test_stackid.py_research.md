# Research: sources/bcc/tests/python/test_stackid.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_stackid.py`
- Purpose: tests stack-trace map collection for kernel stacks and build-id-backed user stacks.
- Important symbols/configuration: `BPF_STACK_TRACE`, `BPF_STACK_TRACE_BUILDID`, `get_stackid(ctx, flags)`, `b.add_module(Get_libc_path())`, `b.ksym` / `b.sym`.
- Dependencies: `bcc`, `os`, `subprocess`, `utils.mayFail`, kernel >= 4.6 / 4.17.
- Integration role: validates stack ID capture, stack trace map lookup, and later symbolization.
- Risks: highly CI/environment sensitive; exact symbols and user stack availability vary. `Get_libc_path()` shells out through `/proc/self/maps`.
- Study notes: the second test shows the extra user-space symbolization step: add the module, then decode build-id trace entries.
