# Research: sources/bpf-next/arch/hexagon/mm/copy_user_template.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/mm/copy_user_template.S`
Purpose: shared assembly template for user-copy routines. Key items: alignment-based 8/4/2/1-byte loops, recursive realignment path when source/destination offsets match, and labels laid out specifically for exception fixups. Dependencies/integration: included by both `copy_from_user.S` and `copy_to_user.S`. Risks/study: label naming (`WXYZ` comment) is part of the fault-fixup contract; edits must preserve that map.
