# Research: sources/bpf-next/include/keys/trusted_dcp.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/trusted_dcp.h`
Backend declaration for DCP-based trusted keys: `dcp_trusted_key_ops`. Same integration role as CAAM/TEE/TPM backend headers. Study note: the symbol name differs from the file stem (`dcp_trusted_key_ops` vs “trusted_key_dcp”), so grep patterns should account for that.
