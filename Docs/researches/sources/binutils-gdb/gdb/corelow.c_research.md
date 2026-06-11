# Research: sources/binutils-gdb/gdb/corelow.c

Source group: `group-000293-5109097726ec`
Grouped report: `Docs/researches/groups/group-000293-5109097726ec_research.md`

## `sources/binutils-gdb/gdb/corelow.c`
Purpose: concrete “core” process-stratum target implementation. It opens core BFDs, synthesizes inferior/thread state, exposes memory/register/note access, and reconstructs file-backed mappings plus build-id relationships.

Important symbols/configuration:
- `core_target` derives from `process_stratum_target`; key overrides are `close`, `detach`, `fetch_registers`, `xfer_partial`, `read_description`, `info_proc`, memory-tagging hooks, and xsave layout fetch.
- `mapped_file_info` indexes mapped files by expected filename, `DT_SONAME`, address range, and reverse build-id-to-filename mapping.
- `build_file_mappings()` reads architecture-provided mapping notes via `gdb_read_core_file_mappings`, opens backing files as `"binary"` BFDs, builds synthetic `target_section`s, tracks unavailable regions, and validates build-ids.
- `core_target_open()` is the main loader: opens/checks the core BFD, pushes the target, initializes inferior pid/threads, optionally finds the exec from build-id/context, imports argv/environment, reports signal/crash info, fetches registers, prints the top frame, and emits `core_file_changed`.
- `rename_vmcore_idle_reg_sections()` rewrites `.reg/0` style sections from Linux vmcores to unique fake LWPs so GDB thread bookkeeping works.
- `xfer_partial()` serves memory from core sections first, then mapped files, then unavailable ranges / lower strata fallback, and also supports `.auxv`, `.wcookie`, shared-library notes, and signal info.

Dependencies:
- BFD/core note APIs, `gdbarch` hooks (`core_parse_exec_context`, regset iteration, shared library note transfer, memtag decode, xsave layout, signal mapping, target description parsing), objfile/build-id lookup, thread/inferior/frame infrastructure, and observer notifications.

Integration role:
- This is the operational backend for `target core` / legacy `core-file`.
- It bridges raw core contents into standard GDB abstractions: inferior lifecycle, register cache population, memory access, shared library discovery, and exec/symbol autoload.

Risks:
- Core mapping fallback to the executable stratum when mapping metadata is absent is explicitly approximate and can return wrong bytes for anonymous/modified mappings.
- Address-to-build-id lookup relies on non-overlapping normalized ranges; malformed mapping inputs could degrade correctness.
- Several behaviors depend on target hooks being implemented correctly; missing hooks silently reduce fidelity.
- Thread reconstruction from section names is heuristic and BFD-format dependent.

Study notes:
- The split between `m_core_section_table`, `m_core_file_mappings`, and `m_core_unavailable_mappings` is central to understanding memory reads.
- Build-id handling is conservative: mismatches reject candidate files; duplicate sonames poison soname-based lookup with `nullptr`.
- `close()` self-deletes after unpush semantics; lifecycle is target-stack managed, not RAII-only.
