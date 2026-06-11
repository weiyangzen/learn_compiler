# Research: sources/bpf-next/lib/kstrtox.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kstrtox.c`
- Purpose: strict string-to-integer/boolean conversion APIs with overflow checking and `_from_user` wrappers.
- Important symbols/config: radix normalization via `_parse_integer_fixup_radix()`, bounded parser `_parse_integer_limit()`, typed frontends `kstrtoull`, `kstrtoll`, `kstrtouint`, `kstrtoint`, `kstrtou16/u8`, `kstrtobool`, and `*_from_user`.
- Dependencies: ctype helpers, math64 for overflow check division, usercopy.
- Integration role: canonical safe replacement for legacy `simple_strto*` parsing throughout the kernel.
- Risks: only bases up to 16 are supported; unsigned parsers reject `-`; `kstrtobool()` accepts only a narrow set of prefixes (`y/n`, `t/f`, `1/0`, `on/off`, etc.).
- Study notes: parser allows one trailing newline before NUL, matching sysfs/proc-style input.
