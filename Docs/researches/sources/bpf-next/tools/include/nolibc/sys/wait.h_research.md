# Research: sources/bpf-next/tools/include/nolibc/sys/wait.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/wait.h`
- Purpose: implements `waitid`, `waitpid`, and `wait` for nolibc.
- Important symbols: `_sys_waitid`, `waitid`, `waitpid`, `wait`; status reconstruction from `siginfo_t`.
- Dependencies: `../arch.h`, `../std.h`, `../types.h`; kernel wait constants and `siginfo_t` via included headers.
- Integration role: converts the richer `waitid()` result model back into traditional `waitpid()` status words.
- Risks/study notes: `waitpid()` manually maps `pid` ranges to `idtype/id`; `INT_MIN` is rejected to avoid overflow on negation. Any mismatch in `si_code` handling would directly affect POSIX-style wait status macros.
