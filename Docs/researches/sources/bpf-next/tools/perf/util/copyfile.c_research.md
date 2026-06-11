# Research: sources/bpf-next/tools/perf/util/copyfile.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/copyfile.c`
- Purpose: file copy helpers, including namespace-aware copies and offset-based copying via `mmap` + `pwrite`.
- Important symbols/config: `copyfile_offset`, `copyfile_mode_ns`, `copyfile_ns`, `copyfile_mode`, `copyfile`; slow path `slow_copyfile` for zero-sized/proc-like files.
- Dependencies: namespace enter/exit helpers, `mmap`, `mkstemp`, `link`, `pread/pwrite`, and global `page_size` from internal lib support.
- Integration role: utility for copying binaries or proc/sysfs-backed files into perf-managed outputs while respecting mount namespaces.
- Risks: `copyfile_offset` unmaps using mutated `off_in + size`, which makes reasoning about length fragile; the temp-file naming logic manually shifts the basename to insert a dot; `link(tmp, to)` requires same filesystem and fails across mounts.
- Study notes: zero-size files are treated as stream-like and copied line-by-line, which is typical for procfs semantics.
