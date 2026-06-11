# Research: sources/bpf-next/include/uapi/linux/binfmts.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/binfmts.h`
Purpose: Small UAPI header for execve/binfmt-related limits and aux-vector flags.

Important symbols/configuration: `MAX_ARG_STRLEN`, `MAX_ARG_STRINGS`, `BINPRM_BUF_SIZE`, and `AT_FLAGS_PRESERVE_ARGV0_BIT`/`AT_FLAGS_PRESERVE_ARGV0`.

Dependencies/integration: Includes `<linux/capability.h>` and forward-declares `struct pt_regs`, though this snippet does not use either directly. These constants are consumed by exec/binary-format handling and by user space mirroring kernel limits.

Risks: `MAX_ARG_STRLEN` depends on `PAGE_SIZE`, so consumers need the surrounding UAPI environment. The comment explicitly says the limit is “essentially random,” so it should be treated as an implementation guardrail rather than a semantic guarantee.

Study notes: This file exports only constants; there is no struct ABI here. The aux flag is relevant for interpreter/binfmt wrappers preserving `argv[0]`.
