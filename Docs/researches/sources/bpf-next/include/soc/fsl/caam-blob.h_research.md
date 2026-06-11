# Research: sources/bpf-next/include/soc/fsl/caam-blob.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/caam-blob.h`
Declares the CAAM blob/protected-key interface. Core constants describe blob overhead and supported algorithms; `struct caam_pkey_info` is a packed protected-key header, and `struct caam_blob_info` bundles input/output DMAable buffers and key modifier. Public APIs are init/exit/process plus inline size-checking wrappers `caam_encap_blob()` and `caam_decap_blob()`.

Integration role is secure key wrapping/unwrapping via CAAM. Risks are buffer sizing correctness, DMAability requirements, and packed/flexible-array parsing of `caam_pkey_info`. Study note: the inline wrappers encode the key size invariants, so they are a useful summary of the ABI contract.
