# Research: sources/elfutils/libebl/libeblP.h

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libebl/libeblP.h`
Internal definition of `struct ebl`, embedding all hook pointers from `ebl-hooks.h` plus cached perf-reg mapping fields, frame/unwind metadata, function-address masking, and function-descriptor support state. This file is the real backend ABI for machine init functions; changes here directly affect every `*_init` implementation and generic wrappers.
