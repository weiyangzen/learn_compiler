# Research: sources/bpf-next/drivers/crypto/intel/ixp4xx/Kconfig

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/ixp4xx/Kconfig`
Purpose: Kconfig entry for the IXP4xx hardware crypto acceleration driver.

Important symbols/configuration:
- `CRYPTO_DEV_IXP4XX` is a `tristate`.
- Depends on `(ARCH_IXP4XX || COMPILE_TEST) && IXP4XX_QMGR && IXP4XX_NPE`.
- Selects AES/DES block modes, AEAD/authenc, and skcipher support.

Dependencies:
- Platform queue manager and NPE support are mandatory.
- Pulls in Crypto API building blocks via `select`.

Integration role:
- Enables compilation/registration of the `ixp4xx_crypto` module.

Risks:
- `select` forces crypto primitives in; dependency issues are handled centrally here rather than in code.

Study notes:
- The help text makes this driver clearly NPE-engine-specific.
