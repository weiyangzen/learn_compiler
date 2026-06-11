# Research: sources/binutils-gdb/gdb/python/py-inferior.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-inferior.c`
- Purpose: implements `gdb.Inferior`, its memory/process/environment APIs, and most Python event emission tied to inferior/thread/objfile lifecycle.
- Important symbols: `inferior_to_inferior_object` maintains one Python wrapper per `inferior` via `registry`; `infpy_read_memory`/`infpy_write_memory`/`infpy_search_memory` expose inferior memory operations; `infpy_set_args`, env mutators, and getters expose launch/process metadata; observer callbacks (`python_on_normal_stop`, `python_on_resume`, `python_new_objfile`, `python_new_inferior`, `python_context_changed`, etc.) emit Python events.
- Dependencies: inferior/thread/progspace/objfile APIs, observer framework, event helpers from `py-event.h`, thread wrappers from `py-infthread.c`, frame wrappers from `py-frame.c`, memory-buffer support from `py-membuf.c`, and architecture wrappers.
- Integration role: central coordination point for Python-facing process state and runtime event delivery; also owns per-inferior thread wrapper maps.
- Risks: object validity is manual (`inferior` pointer nulled on deletion); memory APIs rely on scoped inferior switching and can throw target/memory exceptions; event callbacks assume current inferior/arch availability in several places.
- Study notes: separate the file mentally into three areas: wrapper lifetime/registry, imperative APIs, and observer-to-event glue.
