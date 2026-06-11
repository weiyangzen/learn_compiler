## `sources/bpf-next/security/keys/keyctl.c`
- Purpose: main userspace entrypoints for key management syscalls, including `add_key`, `request_key`, and the `keyctl()` opcode dispatcher.
- Important symbols/config: `KEY_MAX_DESC_SIZE`, `keyrings_capabilities[]`, `key_get_type_from_user()`, and many `keyctl_*` helpers for update/revoke/invalidate/link/search/read/chown/setperm/instantiate/reject/watch/capabilities. Capability bits are compiled from `CONFIG_PERSISTENT_KEYRINGS`, `CONFIG_KEY_DH_OPERATIONS`, `CONFIG_ASYMMETRIC_KEY_TYPE`, `CONFIG_BIG_KEYS`, and `CONFIG_KEY_NOTIFICATIONS`.
- Dependencies: heavily uses `lookup_user_key()`, `key_create_or_update()`, `request_key_and_link()`, `keyring_search()`, `key_link()/key_unlink()/key_move()`, `wait_for_key_construction()`, LSM hooks, credential helpers, and key type methods such as `read`, `asym_query`, `asym_eds_op`, `asym_verify_signature`.
- Integration role: this file is the ABI surface for keyrings; it translates user buffers and opcodes into the internal key subsystem and optional features like persistent keyrings, DH, public-key ops, and watch queues.
- Risks: many paths mix permission overrides (`KEY_AUTHTOKEN_OVERRIDE`, `KEY_SYSADMIN_OVERRIDE`) and partial lookup flags, so behavior depends on subtle state/authority combinations; user-copy and temporary buffer sizing are defensive but spread across many handlers; `KEY_FLAG_KEEP` special cases are important to avoid unexpected administrative operations.
- Study notes: follow `lookup_user_key()` semantics before reading any individual operation; the common instantiation path is `keyctl_assume_authority()` plus `keyctl_instantiate_key_common()` or `keyctl_reject_key()`; the `keyctl()` switch is the syscall opcode map.

## `sources/bpf-next/security/keys/keyctl_pkey.c`
- Purpose: implements `KEYCTL_PKEY_*` operations for asymmetric key query, encrypt/decrypt/sign, and verify.
- Important symbols/config: `kernel_pkey_params`, `keyctl_pkey_params_parse()`, `keyctl_pkey_params_get()`, `keyctl_pkey_params_get_2()`. Accepted info tokens are `enc=` and `hash=`.
- Dependencies: requires keys whose type provides `asym_query`, `asym_eds_op`, and/or `asym_verify_signature`; permissions come from `lookup_user_key(id, 0, KEY_NEED_SEARCH)`.
- Integration role: sits between the generic `keyctl()` dispatcher and asymmetric key type backends, validating buffer sizes against `struct kernel_pkey_query` limits before invoking key type callbacks.
- Risks: parameter parsing rejects duplicate tokens and unknown options, but `_info` is required to be well-formed userspace text; buffer size checks are strict and op-specific, so backend size contracts must stay aligned with `asym_query`; `keyctl_pkey_params_get()` leaks responsibility to always call `keyctl_pkey_params_free()`.
- Study notes: query first to understand max sizes, then compare how `KEYCTL_PKEY_ENCRYPT/DECRYPT/SIGN` share `keyctl_pkey_e_d_s()` while verify is separate because it has two inputs.

## `sources/bpf-next/security/keys/keyring.c`
- Purpose: core keyring implementation: keyring key type definition, keyring indexing, lookup, linking/unlinking/moving, restriction handling, and GC support.
- Important symbols/config: `key_type_keyring`, `KEYRING_SEARCH_MAX_DEPTH`, assoc-array helpers, `key_set_index_key()`, `keyring_search_rcu()`, `key_link()`, `key_move()`, `keyring_restrict()`, `find_keyring_by_name()`. Network-domain tagging depends on `KEY_TYPE_NET_DOMAIN`.
- Dependencies: relies on assoc-array APIs, permission checks via `key_task_permission()`, time/state checks via `key_validate()`, notification hooks, quota accounting, and per-namespace keyring name lists.
- Integration role: this is the main storage/search engine for keyring contents and the enforcement point for cycle detection, link restrictions, and recursive search semantics used by `process_keys.c`, `request_key.c`, and `keyctl.c`.
- Risks: cycle prevention is split across link-time and restriction-time paths and depends on lock ordering (`keyring_serialise_link_lock`, `keyring_serialise_restrict_sem`); search depth is capped at 6, with optional `-ELOOP`; direct-lookup hashing and subtype-bit tagging are correctness-critical low-level mechanisms.
- Study notes: understand the assoc-array key layout first (`hash`, `x`, `type`, `domain_tag`, description tail); then trace `search_nested_keyrings()` because most search semantics and error precedence originate there.

## `sources/bpf-next/security/keys/permission.c`
- Purpose: central permission and validity checks for keys.
- Important symbols/config: `key_task_permission()` maps `enum key_need_perm` to permission bits and then defers to `security_key_permission()`; `key_validate()` checks invalidated, revoked/dead, and expired states.
- Dependencies: credential fields `fsuid`, `fsgid`, group membership, possessor bit handling from `key_ref_t`, and LSM hooks.
- Integration role: shared enforcement layer used throughout lookup, search, and keyctl operations.
- Risks: `KEY_NEED_UNLINK`, `KEY_SYSADMIN_OVERRIDE`, `KEY_AUTHTOKEN_OVERRIDE`, and `KEY_DEFER_PERM_CHECK` bypass bitmask logic and go straight to the LSM; possession permissions are additive, so callers must preserve the possession bit correctly.
- Study notes: this file is short but foundational; pair it with `lookup_user_key()` and `search_process_keyrings_rcu()` to understand why the same key can be accessible or denied depending on possession context.

## `sources/bpf-next/security/keys/persistent.c`
- Purpose: implements persistent per-UID keyrings and `KEYCTL_GET_PERSISTENT`.
- Important symbols/config: `persistent_keyring_expiry`, `key_create_persistent_register()`, `key_create_persistent()`, `key_get_persistent()`, `keyctl_get_persistent()`. Compiled when persistent keyrings are enabled elsewhere.
- Dependencies: uses the user namespace’s `persistent_keyring_register`, `keyring_alloc()`, `find_key_to_update()`, `lookup_user_key()`, `key_link()`, `key_set_timeout()`, and namespace capability checks.
- Integration role: provides a namespace-scoped registry of `_persistent.<uid>` keyrings and links them into caller-provided destination keyrings.
- Risks: creation and lookup race handling depends on `user_namespace->keyring_sem`; access rules differ for self UID vs privileged access; persistent keyrings are non-quota and auto-expire on non-use, which affects lifetime assumptions.
- Study notes: the flow is register lookup/create, destination keyring validation, then link-plus-timeout refresh; compare naming conventions with user/session keyrings in `process_keys.c`.

## `sources/bpf-next/security/keys/proc.c`
- Purpose: exposes `/proc/keys` and `/proc/key-users` views over the key database.
- Important symbols/config: `key_proc_init()`, `proc_keys_*`, `proc_key_users_*`, `proc_keys_show()`, `proc_key_users_show()`.
- Dependencies: walks global RB trees `key_serial_tree` and `key_user_tree`, filters through user namespace mappings, and checks view permission with `key_task_permission()` plus possession detection via `search_cred_keyrings_rcu()`.
- Integration role: diagnostic/observability surface for system-wide keys and per-user quota usage.
- Risks: proc output intentionally hides non-mapped UIDs and non-viewable keys; lock discipline is important because iteration holds `key_serial_lock` or `key_user_lock`; displayed timeout/state fields are derived live and can race with mutation.
- Study notes: `proc_keys_show()` is a good compact summary of key state flags, permissions, and possession semantics; it also shows how procfs presentation depends on namespace ID munging.

## `sources/bpf-next/security/keys/process_keys.c`
- Purpose: manages per-thread, per-process, session, user, and user-session keyrings attached to credentials and tasks.
- Important symbols/config: `root_key_user`, `look_up_user_keyrings()`, `install_*_keyring*_to_cred()`, `search_cred_keyrings_rcu()`, `search_process_keyrings_rcu()`, `lookup_user_key()`, `join_session_keyring()`, `key_change_session_keyring()`.
- Dependencies: credential mutation via `prepare_creds()/commit_creds()`, namespace register keyrings, `keyring_search_rcu()`, `find_keyring_by_name()`, request-key auth payloads, and key permission/validation helpers.
- Integration role: this file defines the keyring search order and special-ID resolution, so it is the bridge between process credentials and the generic keyring engine.
- Risks: `lookup_user_key()` is complex and mixes key creation, special IDs, possession probing, construction waiting, partial lookup, and permission checks; retry-after-cred-change logic (`reget_creds`) is subtle; session keyring replacement for a parent task has strict ownership/threading conditions.
- Study notes: study `lookup_user_key()` carefully; most higher-level syscall behavior depends on its special-keyring semantics and error shaping. Then read `search_process_keyrings_rcu()` for default search precedence.

## `sources/bpf-next/security/keys/request_key.c`
- Purpose: request-key machinery for cache lookup, under-construction key creation, userspace upcalls, and completion waiting.
- Important symbols/config: `key_negative_timeout`, optional `CONFIG_KEYS_REQUEST_CACHE`, `complete_request_key()`, `call_sbin_request_key()`, `construct_get_dest_keyring()`, `construct_alloc_key()`, `request_key_and_link()`, `wait_for_key_construction()`, `request_key_tag()`, `request_key_rcu()`.
- Dependencies: request-key auth keys, process keyring search paths, usermode helper infrastructure, key construction mutexes, destination keyring permissions, and key type optional `request_key` actor override.
- Integration role: this is the miss path behind `request_key()` syscalls and in-kernel key requests; it coordinates cache lookup, temporary authorization, userspace policy, and final instantiation or negation.
- Risks: concurrent requesters are deduplicated through `construct_alloc_key()`, returning `-EINPROGRESS` internally; default destination keyring selection has several fallthrough cases and a permission-skipping exception for requestor keyrings; userspace helper success is judged partly by resulting key state, not just process exit status.
- Study notes: the main control flow is search, optional link, or construct-and-upcall; compare `request_key_and_link()` with `request_key_rcu()` to see what is intentionally unavailable in non-sleepable contexts.

## `sources/bpf-next/security/keys/request_key_auth.c`
- Purpose: defines the internal `.request_key_auth` key type used as an authorization token during key construction.
- Important symbols/config: `key_type_request_key_auth`, `request_key_auth_new()`, `key_get_instantiation_authkey()`, `request_key_auth_read()`, revoke/destroy RCU disposal.
- Dependencies: stores `struct request_key_auth` with target key, destination keyring, originating creds, PID, operation string, and callout info; integrates with search paths via ordinary keyrings.
- Integration role: authorizes later `instantiate`, `reject`, timeout, and security-label operations on keys under construction, and carries context for `/sbin/request-key`.
- Risks: payload lifetime is RCU-managed and split across revoke and destroy paths; nested request-key servicing reuses prior instantiation context if present; auth keys are keyed by hex target serial in their description, so lookup depends on that naming convention.
- Study notes: pair this with `keyctl_assume_authority()` and `construct_key()` to understand the full under-construction authority model.

## `sources/bpf-next/security/keys/sysctl.c`
- Purpose: registers `/proc/sys/kernel/keys/*` tunables for quota and GC policy.
- Important symbols/config: `key_sysctls[]`, `init_security_keys_sysctls()`, gated `persistent_keyring_expiry` under `CONFIG_PERSISTENT_KEYRINGS`.
- Dependencies: global quota variables such as `key_quota_maxkeys`, `key_quota_maxbytes`, `key_gc_delay`, and `persistent_keyring_expiry`.
- Integration role: small configuration surface for runtime tuning of key subsystem resource limits and expiry behavior.
- Risks: this file is simple, but values directly affect quota/accounting behavior across the subsystem; permissive `0644` means root-controlled runtime changes can shift semantics without code changes.
- Study notes: use this alongside `persistent.c` and quota codepaths in `keyctl_chown_key()` / link operations to connect knobs to behavior.

## `sources/bpf-next/security/keys/trusted-keys/Kconfig`
- Purpose: Kconfig for selecting trusted-key backends and the common `HAVE_TRUSTED_KEYS` capability.
- Important symbols/config: `TRUSTED_KEYS_TPM`, `TRUSTED_KEYS_TEE`, `TRUSTED_KEYS_CAAM`, `TRUSTED_KEYS_DCP`, `TRUSTED_KEYS_PKWM`, and the fallback comment when no backend is selected.
- Dependencies: each backend depends on its hardware/software provider (`TCG_TPM`, `TEE`, `CRYPTO_DEV_FSL_CAAM_JR`, `CRYPTO_DEV_MXS_DCP`, `PSERIES_PLPKS`) and some select crypto/ASN.1 support.
- Integration role: controls which backend implementations are compiled into the trusted-key module and whether `trusted_core.c` has source options to choose from.
- Risks: `default y` on backend booleans means backend availability may vary by platform config rather than explicit user choice; TPM backend additionally selects ASN.1/OID helpers required by TPM2 blob encoding.
- Study notes: map these symbols directly to the source files in `trusted-keys/Makefile` and to the source-selection logic in `trusted_core.c`.

## `sources/bpf-next/security/keys/trusted-keys/Makefile`
- Purpose: builds the `trusted` key module and conditionally includes backend sources.
- Important symbols/config: `obj-$(CONFIG_TRUSTED_KEYS) += trusted.o`, `trusted-y += trusted_core.o`, per-backend additions, and the explicit ASN.1 header generation dependency for `trusted_tpm2.o`.
- Dependencies: backend objects are gated by the corresponding Kconfig symbols; TPM support includes `tpm2key.asn1.o`.
- Integration role: encodes the trusted-key build composition and the fact that all backends share one `trusted.o` module image around `trusted_core.o`.
- Risks: build ordering matters for generated ASN.1 artifacts; backend source inclusion must stay consistent with `trusted_key_sources[]` in `trusted_core.c`.
- Study notes: the explicit `$(obj)/trusted_tpm2.o: $(obj)/tpm2key.asn1.h` rule is the ABI/tooling-relevant detail here.

## `sources/bpf-next/security/keys/trusted-keys/trusted_caam.c`
- Purpose: CAAM-backed trusted-key backend using CAAM blob encapsulation/decapsulation, with optional protected-key metadata.
- Important symbols/config: `blobifier`, `KEYMOD`, `get_pkey_options()`, `is_key_pkey()`, `trusted_caam_seal()`, `trusted_caam_unseal()`, `trusted_key_caam_ops`. Assertions tie payload/blob limits to CAAM limits.
- Dependencies: `soc/fsl/caam-blob.h`, `struct caam_blob_info`, `struct caam_pkey_info`, and common trusted-key payload structures.
- Integration role: one backend plugged into `trusted_core.c` through `trusted_key_ops`, registering `key_type_trusted` after CAAM blob support init.
- Risks: option parse failures in `trusted_caam_seal/unseal` return `0` instead of an error after `get_pkey_options()` failure, which looks suspicious because it can mask invalid input; the `"pk"` mode repacks metadata into `p->key` instead of truly unsealing the payload; backend is explicitly non-migratable.
- Study notes: distinguish normal seal/unseal from the protected-key path detected by `pk`; it changes semantics from “recover plaintext key” to “return metadata plus blob”.

## `sources/bpf-next/security/keys/trusted-keys/trusted_core.c`
- Purpose: common trusted-key type implementation and runtime backend selection.
- Important symbols/config: module params `trusted.rng` and `trusted.source`, `trusted_key_sources[]`, static calls `trusted_key_seal/unseal/get_random`, `datablob_parse()`, `trusted_instantiate()`, `trusted_update()`, `trusted_read()`, `key_type_trusted`.
- Dependencies: backend `trusted_key_ops` from TPM/TEE/CAAM/DCP/PKWM, random generation, user-style describe/read patterns, and `trusted_key_payload`.
- Integration role: this is the frontend key type seen by the rest of the key subsystem; backend files only implement seal/unseal/init/exit/random hooks.
- Risks: input format is stringly typed (`new`, `load`, `update` plus backend-specific tail options); `trusted_update()` only permits reseal of migratable keys; static-call targets are selected at init based on the first viable backend, so multi-backend builds still act like a single active source.
- Study notes: start with `init_trusted()` to see backend selection policy, then inspect `trusted_instantiate()` and `trusted_update()` to understand the userspace blob grammar.

## `sources/bpf-next/security/keys/trusted-keys/trusted_dcp.c`
- Purpose: DCP-backed trusted-key backend implementing its own blob format using a hardware-bound AES key plus AES-GCM payload encryption.
- Important symbols/config: `struct dcp_blob_fmt`, module params `dcp_use_otp_key` and `dcp_skip_zk_test`, helpers `do_dcp_crypto()`, `do_aead_crypto()`, `trusted_dcp_seal()`, `trusted_dcp_unseal()`, `test_for_zero_key()`, `dcp_trusted_key_ops`.
- Dependencies: DCP PAES skcipher `"ecb-paes-dcp"`, generic `"gcm(aes)"`, hardware key selection constants, and the common trusted-key payload.
- Integration role: provides a backend when hardware sealing is not native; it wraps a randomly generated blob-encryption key using the DCP device key and stores an authenticated encrypted payload.
- Risks: security depends on the custom blob format and zero-key self-test; authenticated payload length and format version must match exactly on unseal; backend is non-migratable and device-bound by design.
- Study notes: the large comment block is the authoritative format description; compare this backend with CAAM/TEE/TPM to see which ones rely on native secure storage versus a software-defined wrapper format.

## `sources/bpf-next/security/keys/trusted-keys/trusted_pkwm.c`
- Purpose: PKWM backend for IBM PowerVM wrapping/unwrapping of trusted keys.
- Important symbols/config: `getoptions()` for `wrap_flags=`, `trusted_options_alloc()`, `trusted_pkwm_seal()`, `trusted_pkwm_unseal()`, `trusted_pkwm_init()`, `pkwm_trusted_key_ops`.
- Dependencies: `asm/plpks.h` APIs `plpks_wrap_object()`, `plpks_unwrap_object()`, `plpks_wrapping_is_supported()`, and `plpks_gen_wrapping_key()`.
- Integration role: another `trusted_key_ops` backend chosen by `trusted_core.c`, registering the common `trusted` key type when Power wrapping support is present.
- Risks: temporary buffers are page-aligned to 4096 and copied around manually; option validation only allows `wrap_flags <= 2`; backend is non-migratable and tied to platform firmware support.
- Study notes: unlike TPM/TEE, this backend has minimal policy surface and mostly delegates to platform wrapping primitives.

## `sources/bpf-next/security/keys/trusted-keys/trusted_tee.c`
- Purpose: TEE-backed trusted-key backend using an OP-TEE trusted application for get-random, seal, and unseal.
- Important symbols/config: `TA_CMD_GET_RANDOM`, `TA_CMD_SEAL`, `TA_CMD_UNSEAL`, `struct trusted_key_tee_private`, `trusted_tee_seal()`, `trusted_tee_unseal()`, `trusted_tee_get_random()`, TEE client driver probe/remove, `trusted_key_tee_ops`.
- Dependencies: TEE client framework, shared-memory registration, session open/close, and a fixed TA UUID in the driver ID table.
- Integration role: backend registration happens from a TEE client driver probe rather than plain module init, then it registers `key_type_trusted`.
- Risks: all operations depend on successful TEE shared-memory registration and TA invocation; only OP-TEE with `TEE_GEN_CAP_REG_MEM` is matched; failures are mostly flattened to `-EFAULT` after TA errors.
- Study notes: the backend is stateful via global `pvt_data`; study `trusted_key_probe()` to understand when the trusted key type becomes available on TEE systems.

## `sources/bpf-next/security/keys/trusted-keys/trusted_tpm1.c`
- Purpose: TPM-backed trusted-key backend, including TPM 1.2 sealing/unsealing logic and TPM 2 option parsing handoff.
- Important symbols/config: global `chip` and `digests`, many TPM 1.2 helpers (`TSS_rawhmac`, `TSS_authhmac`, `TSS_checkhmac*`, `osap`, `oiap`, `tpm_seal`, `tpm_unseal`), option parser `getoptions()`, `trusted_tpm_seal/unseal/get_random/init/exit`, and `trusted_key_tpm_ops`.
- Dependencies: TPM core APIs, TPM1 command packet construction, TPM2 helpers `tpm2_seal_trusted()` / `tpm2_unseal_trusted()` from `trusted_tpm2.c`, crypto SHA-1/hash info, and PCR extend support.
- Integration role: this is the most featureful backend, supporting migratable semantics, PCR policy/locking, key/blob auth values, TPM1 and TPM2 modes behind a shared trusted-key frontend.
- Risks: the TPM1 code manually constructs and parses binary TPM packets, so buffer offsets and HMAC coverage are brittle; option grammar is dense and TPM-version dependent; `pcrlock` mutates platform state after seal/unseal.
- Study notes: separate TPM1-specific paths from TPM2 dispatch early; `getoptions()` is a key study target because it defines the backend-specific datablob ABI.

## `sources/bpf-next/security/keys/trusted-keys/trusted_tpm2.c`
- Purpose: TPM 2.0 support for trusted keys, including ASN.1 blob encoding/decoding and TPM2 `Create`, `Load`, and `Unseal` command helpers.
- Important symbols/config: `tpm2_key_encode()`, `tpm2_key_decode()`, ASN.1 decoder callbacks `tpm2_key_parent/type/pub/priv`, `tpm2_buf_append_auth()`, `tpm2_seal_trusted()`, `tpm2_load_cmd()`, `tpm2_unseal_cmd()`, `tpm2_unseal_trusted()`.
- Dependencies: ASN.1 encoder/decoder support, OID registry, TPM2 session/HMAC helpers, generated `tpm2key.asn1.h`, and common trusted-key options/payload.
- Integration role: backend submodule used from `trusted_tpm1.c` when the active TPM is TPM2, providing a more structured blob format than the old raw format.
- Risks: supports both “new” ASN.1 blob format and fallback “old format”, which complicates unseal and migratable detection; policy-session support is incomplete and explicitly warns that only password-style policies are realistically usable from this code path.
- Study notes: the ASN.1 encode/decode layer is the tooling/ABI-critical part; it defines how TPM2 sealed blobs are persisted across kernel/userspace boundaries.

## `sources/bpf-next/security/keys/user_defined.c`
- Purpose: implements the generic `user` key type and the write-only-from-userspace `logon` key type.
- Important symbols/config: `key_type_user`, `key_type_logon`, `user_preparse()`, `user_update()`, `user_revoke()`, `user_destroy()`, `user_read()`, `logon_vet_description()`.
- Dependencies: common key payload reservation/accounting, RCU payload replacement, and generic instantiate helpers.
- Integration role: baseline key types for arbitrary user-supplied blobs; `logon` differs mainly by omitting `.read` and vetting descriptions.
- Risks: payloads can be up to 32767 bytes and are copied wholesale; `logon` secrecy only blocks the userspace read op, not all in-kernel access paths; description vetting for `logon` is minimal and only enforces a non-empty `prefix:suffix` form.
- Study notes: this file is a good template for how ordinary key types plug into the subsystem with preparse/update/revoke/destroy/read hooks.

## `sources/bpf-next/security/landlock/Kconfig`
- Purpose: Kconfig for enabling Landlock and its KUnit tests.
- Important symbols/config: `SECURITY_LANDLOCK` selects `SECURITY_NETWORK` and `SECURITY_PATH`; `SECURITY_LANDLOCK_KUNIT_TEST` depends on `KUNIT` and `SECURITY_LANDLOCK`.
- Dependencies: generic `SECURITY` support, optional `KUNIT_ALL_TESTS`, and documentation references for runtime usage/testing.
- Integration role: build-time gate for the Landlock LSM and test coverage.
- Risks: help text notes that enabling the symbol is not sufficient by itself; `landlock,` must also be prepended to `CONFIG_LSM` to activate at boot.
- Study notes: no implementation here, but the config explicitly documents the three userspace syscalls and the test invocation path.

## `sources/bpf-next/security/landlock/Makefile`
- Purpose: build composition for the Landlock LSM.
- Important symbols/config: `obj-$(CONFIG_SECURITY_LANDLOCK) := landlock.o`; core objects include `setup.o`, `syscalls.o`, `object.o`, `ruleset.o`, `cred.o`, `task.o`, `fs.o`, `tsync.o`; optional `net.o` with `CONFIG_INET`; audit objects with `CONFIG_AUDIT`.
- Dependencies: build composition tracks optional networking and audit integrations.
- Integration role: defines the module/object layout of Landlock and highlights which subsystems are conditionally compiled into it.
- Risks: object-level conditionality means behavior and ABI support may vary substantially across configs, especially networking and audit visibility.
- Study notes: this file is the quickest map of Landlock’s implementation split even without the source bodies.
