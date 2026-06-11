# Research: sources/bpf-next/certs/revocation_certificates.S

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/revocation_certificates.S`
Assembly container that exposes the generated `certs/x509_revocation_list` blob and its size as linkable symbols in init rodata. It integrates with late revocation-list loading in `blacklist.c`; the only real risk is keeping symbol size/layout consistent across 32-bit and 64-bit builds.
