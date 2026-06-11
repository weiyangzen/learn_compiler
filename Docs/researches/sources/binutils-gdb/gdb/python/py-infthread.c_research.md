# Research: sources/binutils-gdb/gdb/python/py-infthread.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-infthread.c`
- Purpose: implements `gdb.InferiorThread`, including thread identity, state inspection, handle translation, and thread selection.
- Important symbols: `create_thread_object` binds a thread to its owning inferior wrapper; getters expose `name`, `details`, `num`, `global_num`, `ptid`, `ptid_string`, `inferior`; methods include `switch`, `is_stopped`, `is_running`, `is_exited`, `handle`, `is_valid`; `gdbpy_create_ptid_object` standardizes `(pid, lwp, tid)` tuples.
- Dependencies: thread/inferior target APIs, `inferior_to_inferior_object`, target-specific extra info and thread-handle conversion, and Python dict-wrapper accessors.
- Integration role: companion to `py-inferior.c`; thread objects are stored in each inferior’s thread map and are used by event payloads and selection helpers.
- Risks: object validity is manual (`thread` set to `nullptr` on exit); `ptid_string` temporarily switches inferior context before calling target hooks; thread handles are target-library-specific and may be absent.
- Study notes: thread lifetime is managed externally by `py-inferior.c` observers; this file mostly exposes properties and commands on top of that ownership model.
