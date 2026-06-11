# Research: sources/bpf-next/tools/thermal/lib/log.h

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/lib/log.h`
- Purpose: logging API and convenience macros.
- Important symbols/config: output flags, `logit()` prototype, macros `DEBUG/INFO/WARN/...`, plus `__maybe_unused` fallback.
- Integration role: lightweight common façade over `log.c`.
- Risks: `DEBUG` prefixes function and line, while the other macros do not; callers need to include newlines in format strings themselves.
- Study notes: all thermal tools use this header instead of direct `syslog()` in newer code.
