# Research: sources/binutils-gdb/gold/gold.h

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/gold.h`
- Purpose: central common header for gold-wide basic types, error/reporting APIs, assertions, task-queue entry points, and a few utility helpers.
- Important symbols/configuration: `Exit_status`, `section_size_type`, `section_offset_type`, `gold_*` reporting functions, `gold_unreachable`, `gold_assert`, `convert_types`, `queue_*_tasks`, `cident_section_start_prefix`, `cident_section_stop_prefix`, `is_cident`, `string_hash`, `is_wildcard_string`.
- Dependencies: `config.h`, `ansidecl.h`, `system.h`, system integer/types headers.
- Integration role: nearly every gold source file depends on this header for shared definitions and process-wide interfaces.
- Risks: `gold_assert` is always active and routes to fatal internal-error handling rather than being compiled out. Prefix/hash helpers are simple and pervasive, so subtle behavior changes here would have wide fallout.
- Study notes: `string_hash` intentionally uses the GNU hash-style multiplier for speed; `convert_types` uses a round-trip assertion to catch silent narrowing.
