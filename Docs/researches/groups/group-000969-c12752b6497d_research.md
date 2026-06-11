## `sources/bpf-next/crypto/anubis.c`
- Purpose: generic Linux Crypto API implementation of the Anubis 128-bit block cipher, including key schedule generation, encrypt/decrypt, and module registration under `"anubis"` / `"anubis-generic"`.
- Important symbols: `struct anubis_ctx` stores key length, round count, and both forward (`E`) and inverse (`D`) round keys; `T0`-`T5` and `rc[]` are the precomputed substitution/mix and round-constant tables; `anubis_setkey()` accepts only 16/20/24/28/32/36/40-byte keys and derives `R = 8 + N`.
- Dependencies/integration: uses classic `struct crypto_alg` cipher hooks from `<crypto/algapi.h>` and endian-safe accessors from `<linux/unaligned.h>`; `anubis_encrypt()` / `anubis_decrypt()` are thin wrappers over shared `anubis_crypt()`.
- Risks: table-driven lookups on secret-derived indices are typically timing/cache side-channel sensitive on shared CPUs; this file exposes no built-in self-test vectors; decryption correctness depends on the inverse schedule transform in `anubis_setkey()`.
- Study notes: the implementation is structured as “derive forward keys, derive inverse keys, then run identical round function with different key arrays”; the last round masks table outputs to suppress the final linear layer, matching SPN-style cipher structure.

## `sources/bpf-next/crypto/api.c`
- Purpose: core crypto framework plumbing for algorithm discovery, module loading, larval/probing state, transform allocation, lifecycle management, and some async-request helpers.
- Important symbols: global registry state is `crypto_alg_list`, `crypto_alg_sem`, and `crypto_chain`; larval flow centers on `crypto_larval_alloc()`, `crypto_larval_add()`, `crypto_larval_wait()`, and `crypto_larval_kill()`; allocation path is `crypto_alg_mod_lookup()` -> `__crypto_alloc_tfm*()` / `crypto_create_tfm_node()`.
- Dependencies/integration: tied to module refcounting (`try_module_get`/`module_put`), blocking notifiers, dynamic module autoload (`request_module("crypto-%s", ...)`), and algorithm type frontends via `struct crypto_type`.
- Risks: this file is concurrency-heavy and correctness relies on semaphores, reference counts, and larval completion ordering; `crypto_larval_wait()` has timeout and retry branches that can surface `-EAGAIN`, `-ETIMEDOUT`, `-ELIBBAD`, or FIPS/test-status filtering; callers must pair `crypto_mod_get/put` and `crypto_destroy_tfm()` correctly.
- Study notes: “larval” entries represent placeholder algorithms while a provider is being loaded/tested; FIPS/test gating is enforced during lookup, not just during algorithm registration.

## `sources/bpf-next/crypto/arc4.c`
- Purpose: registers obsolete ARC4 as an `lskcipher` implementation, preserving stream-cipher state across continued requests.
- Important symbols: `crypto_arc4_setkey()` delegates to `arc4_setkey()`, `crypto_arc4_crypt()` copies the initial state into `siv` unless `CRYPTO_LSKCIPHER_FLAG_CONT` is set, and `crypto_arc4_init()` emits a ratelimited warning about obsolete `ecb(arc4)` use.
- Dependencies/integration: depends on `<crypto/arc4.h>` for the actual ARC4 core and `<crypto/internal/skcipher.h>` for `struct lskcipher_alg`; registered as `"arc4"` / `"arc4-generic"` with alias `"ecb(arc4)"`.
- Risks: ARC4 is cryptographically obsolete and the file explicitly warns at init time; the stateful interface means misuse of the continuation flag or `siv` handling can yield incorrect stream position.
- Study notes: this is mostly an adapter layer, not a standalone cipher implementation; both encrypt and decrypt point at the same stream transform routine.

## `sources/bpf-next/crypto/aria_generic.c`
- Purpose: generic Crypto API implementation of the ARIA block cipher, including key expansion, inverse key derivation, block encrypt/decrypt, and module registration.
- Important symbols: `key_rc[]` supplies key schedule constants; `aria_set_encrypt_key()` derives `enc_key`, `aria_set_decrypt_key()` derives `dec_key`, and `aria_set_key()` validates 16/24/32-byte keys while setting `ctx->rounds = (key_len + 32) / 4`.
- Dependencies/integration: leans on `<crypto/aria.h>` for S-boxes/macros/helpers such as `aria_gsrk`, `aria_subst_diff_*`, `aria_m`, and `aria_add_round_key`; exported `aria_set_key()`, `aria_encrypt()`, and `aria_decrypt()` allow reuse outside this file.
- Risks: like other table/S-box software ciphers, secret-dependent memory access patterns may be side-channel relevant; the code assumes helper definitions from `crypto/aria.h` are ABI-compatible with the layout assertions in `aria_set_key()`.
- Study notes: encryption and decryption share `__aria_crypt()` with different round-key arrays; final round uses byte-wise table composition rather than the main alternating odd/even substitution-diffusion loop.

## `sources/bpf-next/crypto/asymmetric_keys/Kconfig`
- Purpose: Kconfig surface for asymmetric key handling, X.509/PKCS#7/PKCS#8 parsers, PE verification, and FIPS signature self-tests.
- Important configuration: `ASYMMETRIC_KEY_TYPE` gates the subsystem; `ASYMMETRIC_PUBLIC_KEY_SUBTYPE` selects `MPILIB`, `CRYPTO_AKCIPHER`, `CRYPTO_SIG`, and hash support; parsers (`X509_CERTIFICATE_PARSER`, `PKCS8_PRIVATE_KEY_PARSER`, `PKCS7_MESSAGE_PARSER`) select ASN.1/OID dependencies.
- Integration role: controls which source groups in `crypto/asymmetric_keys/Makefile` are built; `SIGNED_PE_FILE_VERIFICATION` depends on builtin PKCS#7 parsing; `FIPS_SIGNATURE_SELFTEST*` tie X.509/PKCS#7 verification to RSA/ECDSA hash/provider availability.
- Risks: several dependencies require exact built-in/module relationships, especially `PKCS7_MESSAGE_PARSER=y` for PE verification and the FIPS self-test equality/dependency expressions; `PKCS7_WAIVE_AUTHATTRS_REJECTION_FOR_MLDSA` deliberately relaxes a validation rule.
- Study notes: this Kconfig exposes both policy knobs and parser availability; the ML-DSA waiver option is a notable standards-compatibility exception.

## `sources/bpf-next/crypto/asymmetric_keys/Makefile`
- Purpose: build map for the asymmetric key subsystem, parser-generated ASN.1 objects, and optional self-test / PE verification objects.
- Important structure: base `asymmetric_keys.o` aggregates `asymmetric_type.o`, `restrict.o`, `signature.o`; `public_key.o` is separate behind `CONFIG_ASYMMETRIC_PUBLIC_KEY_SUBTYPE`; X.509, PKCS#8, PKCS#7, and PE support each build their own composite objects.
- Dependencies/integration: explicit generated-header/object dependencies ensure ASN.1 compiler outputs (`*.asn1.c` / `*.asn1.h`) are built before parser objects; `clean-files` removes PKCS#8 generated ASN.1 artifacts.
- Risks: there is a likely typo/inconsistency in the PKCS#8 dependency line, `$(obj)/pkcs8-asn1.o`, whereas the rest of the file uses `pkcs8.asn1.o`; if real, that would affect generated-object dependency tracking.
- Study notes: useful for mapping configuration symbols to translation units before reading parser code.

## `sources/bpf-next/crypto/asymmetric_keys/asymmetric_keys.h`
- Purpose: small internal header for asymmetric-key helpers shared across files in this directory.
- Important symbols: declarations for `asymmetric_key_hex_to_key_id()`, `__asymmetric_key_hex_to_key_id()`, and `asymmetric_key_eds_op()`.
- Dependencies/integration: includes `<keys/asymmetric-type.h>` and provides internal linkage glue between restriction logic, key matching, and key operation dispatch.
- Risks: none in the header itself beyond relying on consistent `struct asymmetric_key_id` layout from the external keys API.
- Study notes: this header is intentionally minimal; most subsystem contracts live in public kernel headers or the local parser headers.

## `sources/bpf-next/crypto/asymmetric_keys/asymmetric_type.c`
- Purpose: implements the `"asymmetric"` key type, including parser registration, key lookup by IDs, preparsing, description, destruction, restrictions, and generic asymmetric operations.
- Important symbols: `find_asymmetric_key()` builds `id:` / `ex:` / `dn:` lookup strings for `keyring_search`; `asymmetric_key_generate_id()` concatenates binary blobs into IDs; `asymmetric_key_match_preparse()` installs custom comparators for ID-based searches; `key_type_asymmetric` wires the key-type methods together.
- Dependencies/integration: depends on parser modules via `register_asymmetric_key_parser()`, on subtype implementations via `struct asymmetric_key_subtype`, and on keyring restriction helpers like `restrict_link_by_builtin_trusted`.
- Risks: parser iteration is first-match/non-`-EBADMSG`, so parser ordering matters; matching semantics are subtle when two IDs are supplied; module ownership and subtype destruction must stay balanced across preparse/destroy paths.
- Study notes: this file is the control plane for asymmetric keys, while actual crypto is delegated to subtypes and parsers; reading `key_type_asymmetric` gives the subsystem entry points.

## `sources/bpf-next/crypto/asymmetric_keys/mscode_parser.c`
- Purpose: parses Microsoft Authenticode “Individual Code Signing” content embedded inside PKCS#7-signed PE files.
- Important symbols: `mscode_parse()` feeds BER-decoded content into the generated `mscode_decoder`; `mscode_note_content_type()` accepts either `OID_msPeImageDataObjId` or the historical pesign bug OID; `mscode_note_digest_algo()` maps content digest OIDs to hash names; `mscode_note_digest()` stores the expected PE digest.
- Dependencies/integration: writes into `struct pefile_context` from `verify_pefile.h`; uses OID utilities and ASN.1 decoder output from `mscode.asn1.h`.
- Risks: only a fixed set of digest OIDs is supported; unsupported/unknown OIDs lead to `-ENOPKG` or `-EBADMSG`; `mscode_note_digest()` allocates and stores digest bytes, so caller cleanup matters.
- Study notes: this file validates the Authenticode metadata, not the PE image bytes themselves; actual file hashing happens later in `verify_pefile.c`.

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_key_type.c`
- Purpose: test-only key type that accepts PKCS#7-wrapped payloads, verifies the PKCS#7 signature, then exposes only the embedded content as a user key.
- Important symbols: module parameter `pkcs7_usage` selects `enum key_being_used_for`; `pkcs7_view_content()` temporarily swaps `prep->data`/`prep->datalen` and reuses `user_preparse()`; `pkcs7_preparse()` calls `verify_pkcs7_signature(..., VERIFY_USE_SECONDARY_KEYRING, usage, ...)`.
- Dependencies/integration: built behind `CONFIG_PKCS7_TEST_KEY`; reuses the generic user key type behavior (`user_free_preparse`, `user_destroy`, `user_read`) after verification succeeds.
- Risks: misuse of `pkcs7_usage` is rejected only at preparse time; this is explicitly for testing, so it should not be read as a general-purpose secure storage format.
- Study notes: the interesting pattern is “verify wrapper, then delegate payload handling to another key type preparse path.”

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_parser.c`
- Purpose: BER parser and message builder for PKCS#7/CMS SignedData blobs, including certificates, signer infos, content extraction, and authenticated-attribute normalization.
- Important symbols: `struct pkcs7_parse_context` tracks message, current signer, cert cache, and raw issuer/serial/SKID fields; `pkcs7_parse_message()` allocates parse state, decodes with `pkcs7_decoder`, then calls `pkcs7_check_authattrs()`; many `pkcs7_note_*` helpers map OIDs, parse versions, attach certs, record authattrs, and finalize each `pkcs7_signed_info`.
- Dependencies/integration: relies on `x509_cert_parse()` for embedded certificates and on OID registry values for algorithm/content handling; exports `pkcs7_free_message()`, `pkcs7_parse_message()`, and `pkcs7_get_content_data()`.
- Risks: validation is intentionally strict in places, e.g. authenticated-attribute consistency, required attributes, Authenticode-only attributes, and version matching; unsupported OIDs convert to `-ENOPKG` rather than soft fallback; the parser stores many raw pointers into the original blob, so lifetime of input data matters.
- Study notes: `pkcs7_note_signed_info()` is where signer identity gets materialized into `auth_ids`; CMS v1 uses issuer+serial, CMS v3 uses SKID.

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_parser.h`
- Purpose: local data-model header for parsed PKCS#7 messages and signer-info records.
- Important symbols: `struct pkcs7_signed_info` stores signer linkage, authenticated-attribute bitset, optional signing time, embedded `public_key_signature`, and flags like `unsupported_crypto` / `blacklisted`; `struct pkcs7_message` stores cert lists, revocation list, version, authattrs state, and content payload metadata.
- Dependencies/integration: includes `<crypto/pkcs7.h>` and `x509_parser.h`; used by parsing, trust validation, and signature verification units.
- Risks: fields like `authattrs`, `msgdigest`, and `data` are pointer/length pairs into external buffers, not owned copies.
- Study notes: the bit indices (`sinfo_has_*`) explain later checks in `pkcs7_verify.c` and parser attribute handlers.

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_trust.c`
- Purpose: validates whether a parsed PKCS#7 message chains back to a trusted keyring.
- Important symbols: `pkcs7_validate_trust_one()` walks from the signer's X.509 cert up its `signer` chain, trying trusted-keyring matches on certificate IDs, then root auth IDs, then direct signer auth IDs; `pkcs7_validate_trust()` aggregates results across all signer infos with priority ordering.
- Dependencies/integration: uses `find_asymmetric_key()` plus `verify_signature()` over either intermediate cert signatures or direct signer signatures; consumes chain information built earlier in parsing/verification.
- Risks: return-value policy is nuanced: `-EKEYREJECTED` outranks success/fallback, `-ENOPKG` is cached only if no trusted chain succeeded, and cycles are handled indirectly via `seen`/`verified` flags on X.509 objects.
- Study notes: this file does trust anchoring only; it assumes the PKCS#7 object is already internally verified.

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_verify.c`
- Purpose: performs internal PKCS#7 signature verification, including digest computation, signer certificate lookup, certificate-chain checking inside the message, detached-data support, and usage-specific policy checks.
- Important symbols: `pkcs7_digest()` hashes either content data or authenticated attributes, with special handling for algorithms where the signature primitive consumes raw data (`algo_takes_data`); `pkcs7_find_key()` binds signer info to a cert in the embedded cert list; `pkcs7_verify_sig_chain()` validates the internal X.509 chain; `pkcs7_verify()` enforces usage rules for module, firmware, kexec PE, unspecified, and BPF signatures.
- Dependencies/integration: uses `crypto_shash`, `public_key_verify_signature()`, `asymmetric_key_id_same()`, and the parsed structures from `pkcs7_parser.h`.
- Risks: several rejection paths are policy-driven rather than syntax-driven, e.g. module signatures with authattrs, firmware signatures without authattrs, or blacklist propagation; detached data must be supplied before verification when content is absent.
- Study notes: the split between `pkcs7_verify()` and `pkcs7_validate_trust()` is important: first check cryptographic/internal consistency, then check external trust roots.

## `sources/bpf-next/crypto/asymmetric_keys/pkcs8_parser.c`
- Purpose: parser module that turns a PKCS#8 private key blob into an asymmetric key payload using the public-key subtype.
- Important symbols: `struct pkcs8_parse_context` tracks last OID, algorithm, and raw key bytes; `pkcs8_note_algo()` currently accepts only `OID_rsaEncryption`; `pkcs8_parse()` BER-decodes and copies out the private key bytes; `pkcs8_key_preparse()` installs `public_key_subtype`, marks `id_type = "PKCS8"`, and sets `key_is_private`.
- Dependencies/integration: registered through `register_asymmetric_key_parser()`; parser actions are generated by `pkcs8.asn1.h`; payload format is whatever `struct public_key` consumers expect later.
- Risks: algorithm support is narrow in this file: non-RSA PKCS#8 returns `-ENOPKG`; only PKCS#8 version 0 is accepted; no key IDs are generated here.
- Study notes: despite the name, the output object is `struct public_key` with a private-key flag, so later ops route through the same subtype as X.509-derived keys.

## `sources/bpf-next/crypto/asymmetric_keys/public_key.c`
- Purpose: software asymmetric-key subtype implementation that adapts stored `struct public_key` material into kernel `crypto_sig` / `crypto_akcipher` operations.
- Important symbols: `software_key_determine_akcipher()` is the main policy router from `(pkey_algo, encoding, hash_algo, op)` to a concrete algorithm name and “signature vs raw akcipher” mode; `software_key_query()` reports supported operations and sizes; `software_key_eds_op()` executes encrypt/decrypt/sign; `public_key_verify_signature()` verifies signatures directly from a `struct public_key`.
- Dependencies/integration: uses kernel crypto frontends `crypto_alloc_sig()` and `crypto_alloc_akcipher()`; exported as `public_key_subtype` for the asymmetric key type.
- Risks: compatibility is string-driven and strict, so mismatched encodings/hash names fail early; the packed key buffer appends `algo` and `paramlen` after raw key bytes, so provider implementations must agree on this format; private keys are permitted for sign/decrypt paths.
- Study notes: RSA is special-cased for both `pkcs1(...)` signature mode and `pkcs1pad(...)` encryption/decryption mode; ECDSA/ECRDSA/ML-DSA use narrower encoding/hash combinations.

## `sources/bpf-next/crypto/asymmetric_keys/restrict.c`
- Purpose: keyring restriction policies for asymmetric keys, covering certificate-signature chaining, CA-only filtering, digsig-only filtering, and explicit key-or-keyring anchoring.
- Important symbols: boot parameter parsing in `ca_keys_setup()` can force builtin-only or a specific CA key ID; `restrict_link_by_signature()` checks signer IDs against a trust keyring and optionally builtin constraints; `restrict_link_by_ca()` / `restrict_link_by_digsig()` enforce X.509 usage flags; `restrict_link_by_key_or_keyring*()` share `key_or_keyring_common()`.
- Dependencies/integration: consumes `asym_auth` signatures and `asym_crypto` public-key flags produced by the X.509 parser; used via restriction lookups in `asymmetric_type.c`.
- Risks: policy behavior varies with build-time configs and destination keyring description (`.secondary_trusted_keys` special case); the matching rules for signer IDs vs trusted asymmetric key IDs are subtle and asymmetric.
- Study notes: this file is primarily about admission control into keyrings, not general signature verification.

## `sources/bpf-next/crypto/asymmetric_keys/selftest.c`
- Purpose: FIPS-oriented self-test harness for X.509 + PKCS#7 verification using built-in certificate, data, and signature blobs.
- Important symbols: `fips_signature_selftest()` allocates a temporary keyring, loads certificates via `x509_load_certificate_list()`, parses the PKCS#7 blob, supplies detached data, runs `pkcs7_verify()`, then `pkcs7_validate_trust()`, and panics on failure; `fips_signature_selftest_init()` runs RSA and ECDSA variants at `late_initcall`.
- Dependencies/integration: depends on `selftest_rsa.c`, `selftest_ecdsa.c`, X.509 loading, and PKCS#7 verification APIs.
- Risks: failures are fatal (`panic()`), which is expected for FIPS self-tests but operationally significant; keyring allocation uses privileged credentials/permissions assumptions.
- Study notes: this is an end-to-end verifier test, not a unit test of individual parser helpers.

## `sources/bpf-next/crypto/asymmetric_keys/selftest.h`
- Purpose: shared declaration header for the FIPS PKCS#7 signature self-tests.
- Important symbols: declares `fips_signature_selftest()` and feature-gated `fips_signature_selftest_rsa()` / `fips_signature_selftest_ecdsa()` with inline no-op fallbacks.
- Dependencies/integration: included by the self-test implementation and algorithm-specific data files.
- Risks: none beyond compile-time gating assumptions.
- Study notes: the no-op wrappers keep the central init path simple regardless of per-algorithm config.

## `sources/bpf-next/crypto/asymmetric_keys/selftest_ecdsa.c`
- Purpose: embeds ECDSA-based X.509 cert, detached content, and PKCS#7 signature test vectors for the self-test harness.
- Important symbols: `certs_selftest_ecdsa_keys`, `certs_selftest_ecdsa_data`, and `certs_selftest_ecdsa_sig` are `__initconst`; `fips_signature_selftest_ecdsa()` passes them to the common helper with label `"ECDSA"`.
- Dependencies/integration: consumed only by `selftest.c` when `CONFIG_FIPS_SIGNATURE_SELFTEST_ECDSA` is enabled.
- Risks: test coverage is limited to the included curve/signature/hash combination shown in comments (P-256 ECDSA with SHA-256).
- Study notes: useful as compact real-world PKCS#7/X.509 sample blobs for tracing parser behavior.

## `sources/bpf-next/crypto/asymmetric_keys/selftest_rsa.c`
- Purpose: embeds RSA-based X.509 cert, detached content, and PKCS#7 signature test vectors for the self-test harness.
- Important symbols: `certs_selftest_rsa_keys`, `certs_selftest_rsa_data`, and `certs_selftest_rsa_sig`; `fips_signature_selftest_rsa()` invokes the shared helper with label `"RSA"`.
- Dependencies/integration: built when `CONFIG_FIPS_SIGNATURE_SELFTEST_RSA` is enabled and called from `selftest.c`.
- Risks: only exercises the commented profile, RSA PKCS#1 v1.5 with SHA-256, so it is not broad algorithm coverage by itself.
- Study notes: the large embedded 4096-bit certificate/signature blobs are pure fixture data; no parsing logic lives here.

## `sources/bpf-next/crypto/asymmetric_keys/signature.c`
- Purpose: common asymmetric-signature wrapper helpers around subtype methods plus cleanup for `struct public_key_signature`.
- Important symbols: `public_key_signature_free()` frees auth IDs, signature bytes, and optionally message digest; `query_asymmetric_key()` and `verify_signature()` dispatch through `struct asymmetric_key_subtype` after basic key-type validation.
- Dependencies/integration: shared by higher-level trust/verification code and subtype implementations.
- Risks: callers must respect `sig->m_free` ownership semantics; all operations hard-fail if the key is not of type `"asymmetric"` or has no subtype payload.
- Study notes: this file is intentionally thin; most crypto semantics live in `public_key.c`.

## `sources/bpf-next/crypto/asymmetric_keys/verify_pefile.c`
- Purpose: verifies Authenticode signatures on PE binaries by parsing PE structure, extracting embedded PKCS#7, parsing Microsoft code-signing metadata, hashing canonical PE contents, and validating trust.
- Important symbols: `pefile_parse_binary()` validates DOS/NT headers, optional header type, checksum field, certificate directory, and section table; `pefile_strip_sig_wrapper()` removes `WIN_CERTIFICATE` framing and checks PKCS#7 shape; `pefile_digest_pe_contents()` hashes headers and canonically ordered sections while skipping checksum and cert table; `verify_pefile_signature()` orchestrates parse -> PKCS#7 verify -> PE digest compare.
- Dependencies/integration: uses `verify_pkcs7_signature()` with callback `mscode_parse`, PE structs from `<linux/pe.h>`, and `crypto_shash` hashing.
- Risks: parsing is boundary-check-heavy and returns `-ELIBBAD` on malformed images; digest correctness depends on exact canonicalization and exclusion rules; only supported digest algorithms provided by `mscode_parser.c` can pass.
- Study notes: Authenticode validation is split cleanly into “signature container trust” and “image bytes match digest in signed content.”

## `sources/bpf-next/crypto/asymmetric_keys/verify_pefile.h`
- Purpose: local header for PE verification context and cross-file declarations.
- Important symbols: `struct pefile_context` stores PE layout facts plus Authenticode digest bytes/hash name; debug macros `kenter` / `kleave`; declaration for `mscode_parse()`.
- Dependencies/integration: shared between `verify_pefile.c` and `mscode_parser.c`.
- Risks: `digest` is dynamically allocated elsewhere and must be freed by the caller of the full verification path.
- Study notes: the context intentionally mixes parser-state and digest-state because the PKCS#7 callback populates fields needed later by the PE hasher.

## `sources/bpf-next/crypto/asymmetric_keys/x509_cert_parser.c`
- Purpose: full X.509 parser that builds `struct x509_certificate`, extracts public key material, signature parameters, names, validity times, extensions, and authority identifiers.
- Important symbols: `x509_cert_parse()` allocates `x509_certificate`, `public_key`, `public_key_signature`, and parse context, BER-decodes the cert, optionally decodes AuthorityKeyIdentifier with `x509_akid_decoder`, copies key/params, derives signature params via `x509_get_sig_params()`, builds issuer+serial ID, and checks self-signedness; many `x509_note_*` callbacks process OIDs, names, signature algorithms, subject keys, extensions, and times.
- Dependencies/integration: relies on generated ASN.1 decoders (`x509.asn1.h`, `x509_akid.asn1.h`), OID registry, and helpers declared in `x509_parser.h` / implemented in `x509_public_key.c`.
- Risks: parser accepts only enumerated public-key and signature algorithms; many fields are validated narrowly (BIT STRING format, extension layouts, time formats, AlgorithmIdentifier consistency), so malformed-but-tolerated-by-other-stacks certs may be rejected.
- Study notes: extension handling here directly sets `KEY_EFLAG_*` policy bits used later by restriction code.

## `sources/bpf-next/crypto/asymmetric_keys/x509_loader.c`
- Purpose: bulk-loads a concatenated DER X.509 certificate list into a keyring as built-in asymmetric keys.
- Important symbols: `x509_load_certificate_list()` scans for DER SEQUENCE headers (`0x30 0x82`), computes each certificate length, and uses `key_create_or_update()` with `KEY_ALLOC_BUILT_IN | KEY_ALLOC_BYPASS_RESTRICTION`.
- Dependencies/integration: used by self-tests and likely other in-kernel certificate bundle loaders; relies on the asymmetric key type’s preparse path to parse certs.
- Risks: malformed input only logs and returns `0`, even on parse problems, so callers do not get a hard failure status here; only the simple long-form length encoding handled by the code is accepted.
- Study notes: this function is loader glue, not a certificate parser.

## `sources/bpf-next/crypto/asymmetric_keys/x509_parser.h`
- Purpose: shared internal header for X.509 certificate objects and parser-related helper declarations.
- Important symbols: `struct x509_certificate` carries linked-list chain info, key/signature objects, IDs, raw DER field pointers, validity window, blacklist hash, and state flags (`seen`, `verified`, `self_signed`, `unsupported_sig`, `blacklisted`); declares `x509_cert_parse()`, `x509_decode_time()`, `x509_get_sig_params()`, and `x509_check_for_self_signed()`.
- Dependencies/integration: includes cleanup helpers, time types, SHA-256 size, and public-key/asymmetric-key interfaces.
- Risks: the struct contains many borrowed pointers into the original certificate blob; ownership and lifetime rules must be honored by callers.
- Study notes: reading this header first helps interpret the PKCS#7 chain-building and trust-validation code.

## `sources/bpf-next/crypto/asymmetric_keys/x509_public_key.c`
- Purpose: converts parsed X.509 certificates into asymmetric-key payloads and computes/validates certificate signature parameters, including blacklist and self-signed detection.
- Important symbols: `x509_get_sig_params()` hashes the TBS portion, checks blacklist status, copies raw signature bytes, and either hashes TBS or passes raw TBS through for algorithms with integrated hashing; `x509_check_for_self_signed()` compares subject/issuer, checks AKID consistency, and verifies self-signatures when possible; `x509_key_preparse()` builds the final key payload, IDs, and description string.
- Dependencies/integration: exports an `asymmetric_key_parser` named `"x509"` and uses `public_key_subtype`; blacklist checking depends on `is_hash_blacklisted()`.
- Risks: unsupported signature algorithms are tolerated by marking `unsupported_sig` rather than failing parse, which shifts failure later to verification/trust paths; self-signed detection blends name equality, AKID checks, and signature verification.
- Study notes: the generated key description is `"<subject>: <serial-or-skid-hex>"`, and `kids->id[2]` is built from raw subject bytes for distinguished-name lookup.

## `sources/bpf-next/crypto/async_tx/Kconfig`
- Purpose: Kconfig switches for the async transfer/RAID offload helpers.
- Important configuration: `ASYNC_CORE` is the base; `ASYNC_MEMCPY`, `ASYNC_XOR`, `ASYNC_PQ`, and `ASYNC_RAID6_RECOV` layer capabilities; `ASYNC_TX_DISABLE_PQ_VAL_DMA` and `ASYNC_TX_DISABLE_XOR_VAL_DMA` force software validation paths.
- Dependencies/integration: options select lower layers like `XOR_BLOCKS`, `ASYNC_PQ`, and `ASYNC_XOR`, controlling which files in `crypto/async_tx/Makefile` build.
- Risks: the disable flags can materially change runtime behavior and performance by bypassing DMA validation support.
- Study notes: this subsystem is really a DMA-acceleration abstraction for memory/parity operations, not a cryptography primitive despite living under `crypto/`.

## `sources/bpf-next/crypto/async_tx/Makefile`
- Purpose: build map for the async_tx core and optional memcpy/xor/PQ/RAID6 components.
- Important structure: `async_tx.o` is the core; higher-level helpers (`async_memcpy.o`, `async_xor.o`, `async_pq.o`, `async_raid6_recov.o`) are individually gated; `raid6test.o` is optional under `CONFIG_ASYNC_RAID6_TEST`.
- Dependencies/integration: directly mirrors the Kconfig capability split.
- Risks: none in the make logic itself.
- Study notes: useful for mapping which source files are required for each async offload feature set.

## `sources/bpf-next/crypto/async_tx/async_memcpy.c`
- Purpose: implements async-or-sync page memcpy using DMA engines when possible and CPU fallback otherwise.
- Important symbols: `async_memcpy()` chooses a DMA channel with `async_tx_find_channel()`, checks alignment with `is_dma_copy_aligned()`, maps source/destination pages into `dmaengine_unmap_data`, prepares `device_prep_dma_memcpy()`, and falls back to `kmap_atomic()` + `memcpy()` + `async_tx_sync_epilog()`.
- Dependencies/integration: depends on DMA engine APIs and the async_tx submission protocol; returns a `dma_async_tx_descriptor *` when asynchronous.
- Risks: alignment and mapping constraints silently push callers onto the synchronous path; correct dependency handling relies on quiescing `submit->depend_tx` before CPU fallback.
- Study notes: this is the simplest async_tx primitive and a good starting point before reading parity code.

## `sources/bpf-next/crypto/async_tx/async_pq.c`
- Purpose: async-or-sync RAID6 P/Q syndrome generation and validation using DMA PQ engines when available.
- Important symbols: `async_gen_syndrome()` maps source/data pages, handles omitted P/Q destinations, and either submits `device_prep_dma_pq()` chains via `do_async_gen_syndrome()` or runs `raid6_call.gen_syndrome()` / `xor_syndrome()` synchronously; `async_syndrome_val()` validates existing P/Q against recomputed parity and can use `device_prep_dma_pq_val()`.
- Dependencies/integration: depends on RAID6 GF tables/callbacks, DMA PQ capabilities, and async_tx helpers; allocates a module-global `pq_scribble_page` at init for sync fallback when one parity output is omitted.
- Risks: many special cases exist around missing blocks, DMA max source counts, disable configs, and scratch-buffer requirements; the synchronous validation path mutates caller-visible block arrays temporarily and requires `submit->scribble`.
- Study notes: the macros `P(b,d)` and `Q(b,d)` are central: last two entries in the block array are always parity destinations/sources.

## `sources/bpf-next/crypto/async_tx/async_raid6_recov.c`
- Purpose: asynchronous RAID6 reconstruction helpers for two missing data blocks or one data plus P block.
- Important symbols: `async_sum_product()` and `async_mult()` are small DMA-or-CPU helpers over GF arithmetic; `async_raid6_2data_recov()` dispatches to special-case paths `__2data_recov_4()`, `__2data_recov_5()`, or general `__2data_recov_n()` depending on how many good sources remain; `async_raid6_datap_recov()` recovers one data block plus P.
- Dependencies/integration: built on async_tx memcpy/xor/PQ primitives and RAID6 GF tables (`raid6_gfexp`, `raid6_gfinv`, `raid6_gfmul`); synchronous fallback uses `raid6_2data_recov()` / `raid6_datap_recov()`.
- Risks: the code mutates `blocks[]` / `offs[]` temporarily to reuse parity generation paths, so reasoning about aliasing matters; recovery assumes callers provide `submit->scribble` for preserving block-array content in fallback paths.
- Study notes: this file is algorithmically denser than the rest of async_tx; the named helpers correspond to classic RAID6 recovery equations over GF(2^8).

## `sources/bpf-next/crypto/async_tx/async_tx.c`
- Purpose: core async_tx chaining/submission logic that routes dependent DMA transactions, handles same-channel chaining vs channel switches, and provides callback triggering and quiescing.
- Important symbols: under `CONFIG_DMA_ENGINE`, module init/exit holds a DMA-engine ref; `__async_tx_find_channel()` prefers the dependent transaction’s channel if it supports the requested capability; `async_tx_submit()` is the main dependency-aware submitter; `async_trigger_callback()` creates an interrupt descriptor when possible; `async_tx_quiesce()` waits for completion and ACKs.
- Dependencies/integration: tightly coupled to DMA-engine descriptor parent/next chaining helpers (`txd_*`) and async_tx flags like `ASYNC_TX_ACK`.
- Risks: correctness depends on descriptor lock ordering and parent/next invariants; synchronous fallback in `async_trigger_callback()` and `async_tx_quiesce()` can panic on DMA errors.
- Study notes: the key concept is that async_tx builds dependency graphs across DMA descriptors while preserving a synchronous fallback path when hardware or descriptor types are unavailable.
