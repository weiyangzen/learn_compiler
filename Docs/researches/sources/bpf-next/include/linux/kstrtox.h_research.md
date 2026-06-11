# Research: sources/bpf-next/include/linux/kstrtox.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kstrtox.h`
- Purpose: checked string-to-integer conversion API for kernel code, including from-user variants and typed wrappers around shared implementations.
- Important symbols/config: core backends are `_kstrtoul()`, `_kstrtol()`, `kstrtoull()`, and `kstrtoll()`. Inline wrappers specialize to `long`, `u64`, `u32`, etc. `kstrtobool()` and corresponding `_from_user` helpers are also exposed.
- Integration role: replaces older `simple_strto*` use where strict validation and overflow detection matter. The wrappers opportunistically reuse `long long` converters when layout/alignment match.
- Risks/study notes: return codes must be checked; comments explicitly discourage `simple_strto*` except for special “stop at first non-digit” parsing cases. Accepted syntax details are documented inline, including optional newline and base autodetection.
