# Research: sources/bpf-next/arch/x86/boot/install.sh

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/install.sh`
Very small install helper that rotates existing `vmlinuz`/`System.map`, copies in the new image, and invokes `lilo` if present. Its role is legacy deployment glue, with obvious risk from unquoted paths and distribution-specific assumptions.
