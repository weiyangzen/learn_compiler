# Research: sources/binutils-gdb/include/xregex2.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/xregex2.h`
- Purpose: full regex API/types header derived from glibc’s regex interface, used as the renamed backend behind `xregex.h`.
- Important symbols: syntax bitmask API (`RE_*`, `RE_SYNTAX_*`), POSIX compile/exec flags (`REG_*`), error enum `reg_errcode_t`, core structs `re_pattern_buffer`, `re_registers`, `regmatch_t`, and the full function prototype set (`re_*`, `reg*`).
- Dependencies: conditionally includes `<stddef.h>` on VMS when POSIX headers do not provide `size_t`; otherwise expects `<sys/types.h>` from callers per POSIX.
- Integration role: shared regex ABI for components that want a bundled implementation independent of libc naming.
- Risks/study notes: this header mixes GNU and POSIX interfaces, plus many conditional compiler-compatibility macros; consumers need to understand whether they are using the renamed `xregex.h` path or raw `xregex2.h`.
