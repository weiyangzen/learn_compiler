# Research: sources/binutils-gdb/gnulib/import/m4/getcwd.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/getcwd.m4`
Purpose: top-level `getcwd` portability logic, combining malloc-on-NULL, POSIX signature, long-path behavior, and abort bugs. Important macros are `gl_FUNC_GETCWD_NULL`, `gl_FUNC_GETCWD_SIGNATURE`, `gl_FUNC_GETCWD_LGPL`, `gl_FUNC_GETCWD`, `gl_PREREQ_GETCWD`; outputs include `REPLACE_GETCWD`, `HAVE_MINIMALLY_WORKING_GETCWD`, `HAVE_PARTLY_WORKING_GETCWD`, and `HAVE_GETCWD_SHORTER`. Integration role: decides between LGPL wrapper and full gnulib replacement. Risks/study notes: replacement criteria are cumulative and conservative; Windows is treated specially because `_getcwd` allocates but has non-POSIX behavior.
