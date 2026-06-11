# Research: sources/bpf-next/arch/s390/boot/string.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/string.c`
- Purpose: boot-safe string/memory helpers, partly by including generic `lib/string.c` with sanitizers disabled and partly by providing small local implementations.
- Important symbols: local `strncmp`, `sized_strscpy`, `memset64`, `skip_spaces`, `strim`, `simple_strtoull`, `simple_strtol`, `kstrtobool`; base autodetection in `simple_guess_base()`.
- Dependencies/integration: used throughout early boot where full kernel runtime/config instrumentation is unavailable.
- Risks/study notes: parser helpers are intentionally limited; e.g. `simple_strtoull()` only handles digit/letter forms and simple `0x`/octal conventions.
