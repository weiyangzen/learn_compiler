# Research: sources/bpf-next/include/uapi/asm-generic/stat.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/stat.h`
Purpose: generic `stat`/`stat64` structure layouts for new architectures.

- Important symbols/config: `STAT_HAVE_NSEC`; `struct stat`; conditional `struct stat64` for 32-bit or `__ARCH_WANT_STAT64`.
- Dependencies: `asm/bitsperlong.h`.
- Integration role: syscall ABI backing `stat`, `fstat`, `newfstatat`, compat shims, and libc struct translations.
- Risks: layout is frozen and padded deliberately; time fields differ between `stat` and `stat64` (`long`/`long long` vs `int`-based time members in compat struct). Wrong arch selection breaks user/kernel struct agreement.
- Study notes: comment explains philosophy: 64-bit arches use `stat`, 32-bit arches generally use `stat64`.
