# Research: sources/bpf-next/include/keys/trusted_tpm.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/trusted_tpm.h`
TPM backend declaration plus TPM2 helper prototypes for sealing and unsealing trusted keys. It exposes `trusted_key_tpm_ops` and typed entry points taking `tpm_chip`, payload, and options structures. Study note: unlike the simpler backend headers, this one also exports explicit TPM2 operation helpers.
