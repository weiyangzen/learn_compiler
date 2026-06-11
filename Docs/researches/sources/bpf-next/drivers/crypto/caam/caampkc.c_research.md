# Research: sources/bpf-next/drivers/crypto/caam/caampkc.c

Source group: `group-001226-5845ef9fe6b3`
Grouped report: `Docs/researches/groups/group-001226-5845ef9fe6b3_research.md`

## `sources/bpf-next/drivers/crypto/caam/caampkc.c`
Purpose: CAAM RSA `akcipher` implementation using direct job descriptors (no shared descriptors), with `crypto_engine` backlog support.

- Important symbols:
  - `struct caam_akcipher_alg caam_rsa` registers the `rsa-caam` transform with encrypt/decrypt/set-key/max-size/init/exit handlers.
  - `zero_buffer` is a module-global zero-filled buffer used to left-pad short RSA inputs up to modulus length.
  - `rsa_edesc_alloc()` builds per-request SG/padding metadata and the storage area for protocol data blocks plus job descriptor.
  - `set_rsa_pub_pdb()`, `set_rsa_priv_f1_pdb()`, `set_rsa_priv_f2_pdb()`, `set_rsa_priv_f3_pdb()` materialize the hardware PDB for each RSA key form.
  - Key parsing/setup lives in `caam_rsa_set_pub_key()`, `caam_rsa_set_priv_key()`, and `caam_rsa_set_priv_key_form()`.

- Behavior/integration:
  - Public operations use modulus `n` and exponent `e`; private operations support three CAAM key forms:
    - `FORM1`: `(n, d)`
    - `FORM2`: `(p, q, d)`
    - `FORM3`: CRT form `(p, q, dP, dQ, qInv)`
  - `caam_rsa_dec()` selects the descriptor form based on parsed private key material.
  - Submission goes through `caam_jr_enqueue()` directly or through `crypto_engine` if backlog is allowed.

- Dependencies:
  - Uses RSA parsers from the crypto API (`rsa_parse_pub_key`, `rsa_parse_priv_key`), CAAM JR transport, and descriptor/PDB helpers declared in `caampkc.h` and other CAAM headers.
  - `caam_pkc_init()` checks PKHA presence in hardware registers before registering algorithms.

- Risks:
  - Input normalization is delicate: leading zeros may be stripped, or missing bytes are supplied via `zero_buffer`; both affect the exact value sent to hardware.
  - Every request maps multiple key pieces and sometimes scratch buffers (`tmp1`, `tmp2`); cleanup correctness depends on key form.
  - Private-key parsing mutates available optimization level: successful CRT extraction upgrades from `FORM2` to `FORM3`.
  - Hard limit is 4096-bit modulus (`caam_rsa_check_key_length()`); larger keys are rejected.

- Study notes:
  - This is decrypt/encrypt oriented; there is no separate sign/verify API surface here.
  - Unlike the hash/symmetric paths, RSA descriptors are built fully per request because there is no shared-descriptor reuse model.
