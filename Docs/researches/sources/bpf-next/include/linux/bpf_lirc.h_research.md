# Research: sources/bpf-next/include/linux/bpf_lirc.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf_lirc.h`
- Purpose: BPF attach/query/detach API surface for LIRC mode2 programs.
- Important symbols:
  - Under `CONFIG_BPF_LIRC_MODE2`: `lirc_prog_attach()`, `lirc_prog_detach()`, `lirc_prog_query()`.
  - Otherwise all return `-EINVAL`.
- Dependencies: UAPI BPF types and `struct bpf_prog`.
- Integration role: narrow subsystem-specific control-plane header.
- Risks:
  - Disabled-config stubs use `-EINVAL`, not `-EOPNOTSUPP`, so callers must interpret errors carefully.
- Study notes: nothing about runtime execution is visible here, only attachment plumbing.
