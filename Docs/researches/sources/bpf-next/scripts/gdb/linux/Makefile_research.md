# Research: sources/bpf-next/scripts/gdb/linux/Makefile

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/Makefile`
Build logic for the Python GDB helpers. It optionally creates out-of-tree symlinks for `*.py`, and always generates `constants.py` from `constants.py.in` by preprocessing it with the C preprocessor and stripping the C-header prelude with `sed`. This file sits at the build/runtime boundary: generated constants are what make the Python helpers match the target kernel build. Risk is coupling to Kbuild variables and the exact `<!-- end-c-headers -->` marker; if preprocessing output format changes, the generated Python breaks.
