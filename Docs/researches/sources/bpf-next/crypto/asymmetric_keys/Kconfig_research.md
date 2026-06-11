# Research: sources/bpf-next/crypto/asymmetric_keys/Kconfig

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/Kconfig`
- Purpose: Kconfig surface for asymmetric key handling, X.509/PKCS#7/PKCS#8 parsers, PE verification, and FIPS signature self-tests.
- Important configuration: `ASYMMETRIC_KEY_TYPE` gates the subsystem; `ASYMMETRIC_PUBLIC_KEY_SUBTYPE` selects `MPILIB`, `CRYPTO_AKCIPHER`, `CRYPTO_SIG`, and hash support; parsers (`X509_CERTIFICATE_PARSER`, `PKCS8_PRIVATE_KEY_PARSER`, `PKCS7_MESSAGE_PARSER`) select ASN.1/OID dependencies.
- Integration role: controls which source groups in `crypto/asymmetric_keys/Makefile` are built; `SIGNED_PE_FILE_VERIFICATION` depends on builtin PKCS#7 parsing; `FIPS_SIGNATURE_SELFTEST*` tie X.509/PKCS#7 verification to RSA/ECDSA hash/provider availability.
- Risks: several dependencies require exact built-in/module relationships, especially `PKCS7_MESSAGE_PARSER=y` for PE verification and the FIPS self-test equality/dependency expressions; `PKCS7_WAIVE_AUTHATTRS_REJECTION_FOR_MLDSA` deliberately relaxes a validation rule.
- Study notes: this Kconfig exposes both policy knobs and parser availability; the ML-DSA waiver option is a notable standards-compatibility exception.
