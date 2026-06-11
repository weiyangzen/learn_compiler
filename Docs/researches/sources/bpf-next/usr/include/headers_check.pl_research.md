# Research: sources/bpf-next/usr/include/headers_check.pl

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/usr/include/headers_check.pl`
Perl validator for exported headers. It checks that `#include <asm*/linux*>` targets are actually exported, flags `extern`-style declarations that leak kernel internals to userspace, and discourages `#include <asm/types.h>` outside a few exceptions. Study note: the checks are heuristic and intentionally simple.
