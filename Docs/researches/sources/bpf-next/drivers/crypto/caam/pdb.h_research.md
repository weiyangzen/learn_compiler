# Research: sources/bpf-next/drivers/crypto/caam/pdb.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/pdb.h`
- Purpose: defines protocol data block layouts and option bits for CAAM protocol offload descriptors: IPsec, WiFi, WiMAX, MacSec, TLS/DTLS/SRTP, DSA/ECDSA, and RSA.
- Important symbols/configuration: many `PDBOPTS_*` and shift/mask constants plus packed structs such as `ipsec_encap_pdb`, `tls_block_encap_pdb`, `rsa_pub_pdb`, and `rsa_priv_f{1,2,3}_pdb`. The `SIZEOF_RSA_*_PDB` macros depend on `caam_ptr_sz`, so PDB size is runtime pointer-width-sensitive.
- Dependencies: `compat.h`, CAAM pointer-size globals, and protocol/descriptor constants.
- Integration role: ABI description layer used by descriptor emitters such as `pkc_desc.c` and likely offload paths not shown here.
- Risks: these structs encode hardware-facing layouts; alignment, endianness, and pointer-size assumptions matter. Flexible array members like `ip_hdr[]` require careful allocation by callers.
- Study notes: this file is a data-layout reference; actual descriptor sequencing lives elsewhere.
