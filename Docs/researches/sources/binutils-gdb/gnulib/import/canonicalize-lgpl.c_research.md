# Research: sources/binutils-gdb/gnulib/import/canonicalize-lgpl.c

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/canonicalize-lgpl.c`
Purpose: substantial `realpath`/`canonicalize_file_name` implementation handling `.`/`..`, duplicate separators, symlinks, cwd-relative input, allocation, and error reporting. Important symbols include `file_accessible`, `suffix_requires_dir_check`, `dir_check`, `realpath_stk`, `__eloop_threshold`, `scratch_buffer`, and the libc/non-libc symbol remapping layer. Integration role is a full portability implementation with both gnulib and glibc-facing entry points, including versioned/weak aliases. Risks: this code is path-resolution-critical, rich in platform conditionals, and sensitive to symlink loops, buffer growth, and differing filesystem semantics.
