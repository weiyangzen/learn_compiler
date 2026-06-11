# Research: sources/bpf-next/tools/net/ynl/ynltool/json_writer.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/ynltool/json_writer.c`
- Purpose: tiny streaming JSON emitter with optional pretty-printing and automatic separator management.
- Important symbols: opaque `struct json_writer`, `jsonw_new/destroy`, `jsonw_start_object/array`, `jsonw_name`, type emitters (`jsonw_uint`, `jsonw_bool`, etc.), and combined field helpers.
- Dependencies: stdio/varargs/assert/malloc/inttypes; public API in `json_writer.h`.
- Integration role: shared output backend for `ynltool` JSON mode, including error output in `main.c`.
- Risks/study notes: `jsonw_puts()` escapes common control characters and quotes/backslashes but not arbitrary non-printable Unicode/control bytes. State machine is simple and assertion-heavy; misuse shows up as depth assertion failures.
