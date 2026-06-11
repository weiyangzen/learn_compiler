# Research: sources/bpf-next/tools/thermal/lib/log.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/lib/log.c`
- Purpose: small logging backend with syslog/stdout/stderr routing and string-to-level parsing.
- Important symbols: globals `__ident`, `__options`; `log_str2level()`, `logit()`, `log_init()`, `log_exit()`.
- Dependencies: libc stdio/syslog.
- Integration role: shared logging service for thermal tools.
- Risks: `logit()` reuses the same `va_list` for `vsyslog()` and multiple `vfprintf()` calls without `va_copy`, which is undefined behavior after the first consumer. `log_init()` also rejects levels numerically greater than `LOG_DEBUG`, which matches syslog priority ordering but is easy to misread.
- Study notes: output selection is bitmask-driven (`TO_SYSLOG`, `TO_STDOUT`, `TO_STDERR`).
