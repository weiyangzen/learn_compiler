# Research: sources/bpf-next/arch/sparc/lib/U3copy_to_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/U3copy_to_user.S`
Store-side wrapper over `U3memcpy.S` using AIUS stores/block stores and a visible `%asi` preamble that falls back to `raw_copy_in_user`. It also provides FP exception-table suffixing (`y##_fp`) for VIS paths and `EX_RETVAL(0)`. Integration is straightforward; risk is split policy between wrapper and template.
