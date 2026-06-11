# Research: sources/bpf-next/tools/testing/selftests/lsm/common.h

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lsm/common.h`
Purpose: header exposing direct syscall wrappers and helper prototypes for LSM selftests.

Important symbols/configuration: inline wrappers for `lsm_get_self_attr`, `lsm_set_self_attr`, `lsm_list_modules` using `syscall(__NR_...)`; helper declarations.

Dependencies: kernel syscall numbers/macros must already be available via included headers.

Integration role: isolates compatibility wrappers so test files can call new syscalls even if libc lacks wrappers.

Risks: no direct include of `<sys/syscall.h>` here, so successful compilation relies on transitive includes in consumers.

Study notes: `#ifndef lsm_get_self_attr` style guards are meant to coexist with future libc-provided wrappers.
