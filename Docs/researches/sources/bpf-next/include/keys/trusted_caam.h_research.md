# Research: sources/bpf-next/include/keys/trusted_caam.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/trusted_caam.h`
Backend declaration for CAAM-based trusted keys: `trusted_key_caam_ops`. It is a tiny plug-in header whose role is to expose one `trusted_key_ops` implementation to the core trusted-key code. No extra risks beyond backend selection.
