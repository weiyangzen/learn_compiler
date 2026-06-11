# Research: sources/bpf-next/drivers/crypto/starfive/jh7110-rsa.c

Source group: `group-001250-891f27de24df`
Grouped report: `Docs/researches/groups/group-001250-891f27de24df_research.md`

## `sources/bpf-next/drivers/crypto/starfive/jh7110-rsa.c`
- Purpose: StarFive RSA `akcipher` driver implementing modular exponentiation on the JH7110 PKA block, with fallback to `rsa-generic`.
- Core flow: key material is parsed with `rsa_parse_pub_key()` / `rsa_parse_priv_key()`, normalized into `struct starfive_rsa_key`, then `starfive_rsa_enc_core()` copies input SG data into request scratch space, left-pads to word alignment, and runs `starfive_rsa_cpu_start()`. That routine converts operands into Montgomery form, performs square-and-multiply using `CRYPTO_CMD_AARN`/`AERN`, then converts back.
- Important symbols/config: PKA registers at `STARFIVE_PKA_REGS_OFFSET`; commands `CRYPTO_CMD_PRE`, `ARN`, `AERN`, `AARN`; reset value `STARFIVE_RSA_RESET`; bit extraction helper `starfive_rsa_get_nbit()`. `starfive_rsa_max_size()` reports hardware modulus size when loaded, else fallback size.
- Integration role: `starfive_rsa_init_tfm()` allocates fallback `rsa-generic`; oversize moduli (`raw_key.n_sz > STARFIVE_RSA_MAX_KEYSZ + 1`) leave `rsa_key.key_sz == 0`, causing encrypt/decrypt to route through fallback. Registration is a single `akcipher_alg` named `rsa` / `starfive-rsa`.
- Dependencies: kernel akcipher/rsa internals, StarFive cryp context definitions from `jh7110-cryp.h`, PKA status bits/constants from that header.
- Risks: same shared `ctx->rctx` pattern as the hash driver can race across concurrent requests on one TFM. The implementation is fully synchronous in encrypt/decrypt, so it does not use the crypto engine queue and may block the caller on long exponentiations. Output length is validated against `key_sz`, but the code shown does not update `req->dst_len`, so caller-visible size handling depends on external API expectations.
