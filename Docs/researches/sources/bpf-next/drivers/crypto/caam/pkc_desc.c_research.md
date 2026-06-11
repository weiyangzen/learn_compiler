# Research: sources/bpf-next/drivers/crypto/caam/pkc_desc.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/pkc_desc.c`
- Purpose: emits job descriptors for RSA public and private operations using the PDB structs from `pdb.h`.
- Important symbols: `init_rsa_pub_desc()`, `init_rsa_priv_f1_desc()`, `init_rsa_priv_f2_desc()`, and `init_rsa_priv_f3_desc()` each call `init_job_desc_pdb()`, append the PDB fields in order, then append the appropriate RSA protocol operation selector.
- Dependencies: `caampkc.h` for type declarations, `desc_constr.h`, and RSA PDB size/layout macros.
- Integration role: descriptor-construction helper layer for CAAM PKC operations; higher-level RSA code can fill a PDB and ask these helpers to build the actual job descriptor.
- Risks: these helpers assume the caller already prepared correct DMA addresses and scratch buffers, especially for form 2/3 temporary buffers. There is no local validation of key form consistency or buffer sizing.
- Study notes: this file is a clean example of how PDB structs become job descriptors with minimal extra logic.
