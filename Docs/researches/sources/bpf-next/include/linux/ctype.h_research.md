# Research: sources/bpf-next/include/linux/ctype.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/ctype.h`
Kernel-local character classification and case-conversion API backed by `_ctype[]`, plus fast helpers like `_tolower()` and `isodigit()`. It avoids libc semantics and explicitly does not handle `EOF`; users need to note the custom `isdigit()` implementation path and that macros evaluate through unsigned-char indexing.
