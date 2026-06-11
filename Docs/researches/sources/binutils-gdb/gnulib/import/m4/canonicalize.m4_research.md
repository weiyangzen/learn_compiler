# Research: sources/binutils-gdb/gnulib/import/m4/canonicalize.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/canonicalize.m4`
Configures support for `canonicalize_file_name` and `realpath`, and tests whether the host implementation handles several tricky cases correctly. Important macros are `gl_FUNC_CANONICALIZE_FILENAME_MODE`, `gl_CANONICALIZE_LGPL`, `gl_CANONICALIZE_LGPL_SEPARATE`, and `gl_FUNC_REALPATH_WORKS`; the runtime test covers malloc-returning `realpath`, trailing slashes, symlink paths, and Linux `//` handling. It integrates with gnulib pathname canonicalization replacements. Risk is substantial because the probe encodes many nuanced pathname semantics and cross-compile guesses may diverge from reality.
