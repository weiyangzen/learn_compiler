## `sources/bpf-next/security/integrity/ima/ima_template_lib.c`
- Purpose: core IMA template-field library for serializing, parsing, and rendering measurement fields such as digests, names, signatures, inode metadata, and protected xattrs.
- Important symbols: `ima_write_template_field_data()` allocates/stores field payloads; `ima_show_template_*()` choose ASCII vs binary encodings; `ima_parse_buf()` walks length-prefixed field blobs with optional `len_mask` and enforcement flags; `ima_eventdigest_*_init()` build old, `ng`, and `ngv2` digest formats; `ima_eventname_*_init()`, `ima_eventsig_init()`, `ima_eventmodsig_init()`, inode/xattr initializers populate concrete template fields.
- Dependencies/config: relies on global IMA state and helpers from `ima.h`/integrity code such as `ima_canonical_fmt`, `ima_hash_algo`, `hash_algo_name[]`, `hash_digest_size[]`, `ima_calc_file_hash()`, `ima_calc_boot_aggregate()`, `ima_get_modsig_digest()`, EVM xattr readers, and VFS xattr APIs.
- Integration role: this is the formatting boundary between runtime integrity events and the measurement list / binary template ABI; digest prefix formats and canonical endianness directly affect userspace parsers.
- Risks/study notes: string fields replace spaces with `_`, which is deliberate but lossy; `ima_eventdigest_init_common()` embeds metadata as `<type>:<algo>:\0<digest>` and show code depends on that exact layout; several init helpers return `0` for “field absent” rather than hard failure, so callers must distinguish empty field from error paths carefully.

## `sources/bpf-next/security/integrity/ima/ima_template_lib.h`
- Purpose: public header for IMA template-field helpers.
- Important symbols: exposes display helpers, `ima_parse_buf()`, and the per-field `*_init()` constructors for digests, names, signatures, inode DAC/mode, and inode xattr lists; defines `ENFORCE_FIELDS` and `ENFORCE_BUFEND` parse checks.
- Dependencies/config: includes `linux/seq_file.h` and local `ima.h`, so exported APIs are tied to kernel seq-file output and IMA internal field/event structs.
- Integration role: stable internal contract used by other IMA template code to construct and emit measurement records.
- Risks/study notes: API is broad but intentionally thin; semantics like “return 0 when a field is intentionally omitted” are not encoded in the prototypes, so call sites must know per-helper behavior.

## `sources/bpf-next/security/integrity/integrity.h`
- Purpose: central integrity subsystem header defining shared wire/layout structures, keyring IDs, and feature-gated helper prototypes.
- Important symbols: `enum evm_ima_xattr_type`; packed `evm_ima_xattr_data`, `ima_digest_data`, `ima_max_digest_data`, `signature_v2_hdr`, and `ima_file_id`; keyring IDs `INTEGRITY_KEYRING_*`; verification/loading/audit entry points.
- Dependencies/config: heavily conditioned on `CONFIG_INTEGRITY_*`, `CONFIG_IMA_*`, and `CONFIG_EVM_*`; uses crypto hash constants, audit, keyring, LSM, and EFI/secure-boot-adjacent infrastructure.
- Integration role: ABI-sensitive structure definitions here are consumed by IMA/EVM, modsig verification, and platform certificate loading.
- Risks/study notes: packed layouts and `static_assert()` checks show these structs are format-critical; many helpers compile to stubs returning `-EOPNOTSUPP` or no-op, so behavior varies sharply by config.

## `sources/bpf-next/security/integrity/integrity_audit.c`
- Purpose: emits integrity subsystem audit records and parses the boot param controlling informational audit noise.
- Important symbols: `integrity_audit_setup()` parses `integrity_audit=` boot arg; `integrity_audit_msg()` is a thin wrapper; `integrity_audit_message()` formats PID/UID/loginuid/session/op/cause/comm/name/dev/inode/result.
- Dependencies/config: uses kernel audit APIs and `integrity.h`; global `integrity_audit_info` gates informational messages.
- Integration role: shared audit sink for IMA/EVM/integrity call sites.
- Risks/study notes: `audit_info == 1` is treated specially as skippable info-level output; record formatting is stringly typed, so downstream audit tooling depends on field names staying stable.

## `sources/bpf-next/security/integrity/platform_certs/efi_parser.c`
- Purpose: generic parser for EFI signature lists (ESL) that iterates typed sublists and dispatches each element to a handler chosen by GUID.
- Important symbols: `parse_efi_signature_list()` validates list sizes, header sizes, element sizes, overrun conditions, and handler selection via `get_handler_for_guid()`.
- Dependencies/config: consumes EFI structure types and handler typedefs from `<linux/efi.h>`.
- Integration role: shared parsing engine behind UEFI, PowerPC secvar, and other platform certificate loaders.
- Risks/study notes: returns `-EBADMSG` on malformed lists but cannot propagate errors from handlers by design; the code assumes handlers are side-effect only and non-failing.

## `sources/bpf-next/security/integrity/platform_certs/keyring_handler.c`
- Purpose: maps known EFI signature-list GUIDs to concrete actions such as loading certs into keyrings, blacklisting hashes, or adding revocations.
- Important symbols: `get_handler_for_db()`, `get_handler_for_mok()`, `get_handler_for_ca_keys()`, `get_handler_for_code_signing_keys()`, `get_handler_for_dbx()`; helpers `uefi_blacklist_x509_tbs()`, `uefi_blacklist_binary()`, `uefi_revocation_list_x509()`.
- Dependencies/config: depends on EFI GUID constants, blacklist helpers, secondary/platform/machine keyring loaders, and `CONFIG_INTEGRITY_MACHINE_KEYRING`.
- Integration role: policy table between parsed ESL GUID types and kernel trust stores / blacklist behavior.
- Risks/study notes: only a small set of GUIDs is recognized; unrecognized types are silently ignored by returning `NULL`, which is safe but may hide unsupported firmware content.

## `sources/bpf-next/security/integrity/platform_certs/keyring_handler.h`
- Purpose: declarations for platform certificate handlers plus a reusable DMI quirk macro.
- Important symbols: prototypes for handler selectors and blacklist helpers; `UEFI_QUIRK_SKIP_CERT(vendor, product)` macro expands to a DMI match initializer.
- Dependencies/config: depends only on EFI types in visible code.
- Integration role: shared header for UEFI/PowerPC/platform certificate loader code.
- Risks/study notes: header declares non-`uefi_` blacklist helpers while the implementation shown defines `uefi_*` static helpers instead, so some declarations are likely for other translation units not included here.

## `sources/bpf-next/security/integrity/platform_certs/load_ipl_s390.c`
- Purpose: s390-specific late init loader for certificates stored in the IPL report.
- Important symbols: `load_ipl_certs()` walks a length-prefixed blob at `ipl_cert_list_addr` and feeds each cert to `add_to_platform_keyring()`.
- Dependencies/config: depends on s390 boot data globals and platform keyring loader.
- Integration role: architecture-specific trust bootstrap into the platform keyring.
- Risks/study notes: parsing is minimal and assumes the firmware-provided list is well-formed; no explicit bounds check on each `len` beyond the enclosing `end` pointer walk.

## `sources/bpf-next/security/integrity/platform_certs/load_powerpc.c`
- Purpose: PowerPC secure-variable loader that reads firmware db/dbx/trustedcadb/moduledb lists, parses ESL data, and routes entries to appropriate keyrings/blacklists.
- Important symbols: `get_cert_list()` reads secvars with a size probe then a second fetch; `load_powerpc_certs()` handles supported implementations, optional 8-byte PLPKS timestamp prefix, and per-variable parse/dispatch.
- Dependencies/config: requires `secvar_ops`, PowerPC secure boot/secvar support, `parse_efi_signature_list()`, and handler selectors from `keyring_handler.h`.
- Integration role: PowerPC analog to UEFI db/dbx/MOK import, with extra CA and module-signing databases.
- Risks/study notes: unsupported secvar formats abort all loading; parsing errors are logged but mostly non-fatal after fetch succeeds; the `extract_esl` macro mutates both pointer and size and is worth tracing carefully.

## `sources/bpf-next/security/integrity/platform_certs/load_uefi.c`
- Purpose: UEFI runtime-services loader for db, dbx, MokListXRT, and MokListRT certificates/hashes.
- Important symbols: `uefi_skip_cert[]` DMI quirk table for T2 Macs; `uefi_check_ignore_db()` honors shim’s `MokIgnoreDB`; `get_cert_list()` does EFI variable size probe/read; `load_moklist_certs()` prefers EFI MOKvar config table before raw variable; `load_uefi_certs()` orchestrates all imports.
- Dependencies/config: EFI runtime services, DMI, secure boot state, shim lock GUID, and platform/machine/blacklist handlers.
- Integration role: main x86/UEFI trust-anchor and revocation ingestion path for integrity keyrings.
- Risks/study notes: returns `false` from an `int` function on some early exits, effectively `0`; MOKx is only trusted when secure boot is enabled; firmware quirks are safety-critical because reading some vars can crash runtime services.

## `sources/bpf-next/security/integrity/platform_certs/machine_keyring.c`
- Purpose: initializes and populates the machine keyring, with UEFI-specific policy on whether MOK keys are trusted there.
- Important symbols: `machine_keyring_init()`, `add_to_machine_keyring()`, `uefi_check_trust_mok_keys()`, cached `trust_moklist()`, and exported `imputed_trust_enabled()`.
- Dependencies/config: integrity keyring init/load APIs, EFI MOKvar table lookup, and optional fallback to platform keyring.
- Integration role: separate trust domain for machine keys, especially MOK-derived keys when explicitly trusted.
- Risks/study notes: failed machine-keyring restriction checks may silently fall back into platform keyring when configured; trust of imputed MOK keys is cached on first check.

## `sources/bpf-next/security/integrity/platform_certs/platform_keyring.c`
- Purpose: initializes the platform keyring and provides a boot-time helper to add certificates without trust-chain validation.
- Important symbols: `add_to_platform_keyring()` and `platform_keyring_init()`.
- Dependencies/config: integrity keyring init/load APIs.
- Integration role: foundational firmware/platform trust store used by UEFI/PowerPC/s390 importers and optionally by IPE policy verification.
- Risks/study notes: helper intentionally bypasses chain validation during early boot; correctness depends on trusted firmware sources and restricted call sites.

## `sources/bpf-next/security/ipe/Kconfig`
- Purpose: build-time configuration surface for the Integrity Policy Enforcement LSM.
- Important symbols/config: top-level `SECURITY_IPE`; embedded boot policy path `IPE_BOOT_POLICY`; optional signature verification against secondary/platform keyrings; property toggles for dm-verity and fs-verity features; `SECURITY_IPE_KUNIT_TEST`.
- Dependencies/config: requires `SECURITYFS`, `AUDIT`, `AUDITSYSCALL`; selects SHA-256, PKCS7 parsing, and system data verification; property options follow `DM_VERITY`, `FS_VERITY`, and signature-related configs.
- Integration role: shapes both compiled feature set and runtime policy language surface.
- Risks/study notes: property keywords in parser/audit/eval must stay aligned with these config gates; boot policy embeds a file path into the build, not a runtime lookup.

## `sources/bpf-next/security/ipe/Makefile`
- Purpose: build rules for IPE objects and generated boot policy source.
- Important symbols/config: `quiet_cmd_polgen`/`cmd_polgen`; generated target `boot_policy.c`; object list for core IPE; optional `policy_tests.o` under `CONFIG_SECURITY_IPE_KUNIT_TEST`.
- Dependencies/config: requires `scripts/ipe/polgen/polgen` and `CONFIG_IPE_BOOT_POLICY`.
- Integration role: ties Kconfig boot policy selection to a generated C source compiled into the kernel.
- Risks/study notes: generated `boot_policy.c` is a build artifact and explicitly cleaned; failures in `polgen` would break IPE builds even before C compilation.

## `sources/bpf-next/security/ipe/audit.c`
- Purpose: emits IPE-specific audit records for rule matches, policy load/activation, and enforcement-mode changes.
- Important symbols: lookup tables `audit_op_names`, `audit_hook_names`, `audit_prop_names`; `ipe_audit_match()`, `ipe_audit_policy_load()`, `ipe_audit_policy_activation()`, `ipe_audit_enforce()`; `audit_rule()` pretty-prints a matched rule approximation.
- Dependencies/config: uses kernel audit APIs, SHA-256 over `p->pkcs7`, and IPE policy/eval/digest structures.
- Integration role: main observability path for policy decisions and control-plane changes.
- Risks/study notes: policy digest auditing hashes only `pkcs7` content, so unsigned policies need special handling and are emitted with `?`; audit strings are ABI-like for log consumers.

## `sources/bpf-next/security/ipe/audit.h`
- Purpose: audit API declarations for IPE.
- Important symbols: prototypes for match, policy-load, policy-activation, and enforcement-change audit hooks.
- Dependencies/config: includes `policy.h`, so the API is expressed in IPE internal policy types.
- Integration role: small interface used by evaluation, fs control nodes, and policy management code.
- Risks/study notes: no feature guards here; callers assume audit support is available because `SECURITY_IPE` itself already depends on audit.

## `sources/bpf-next/security/ipe/digest.c`
- Purpose: digest parsing/comparison/auditing helpers for IPE property values.
- Important symbols: `ipe_digest_parse()` parses `<alg>:<hex>` strings into `struct digest_info`; `ipe_digest_eval()` compares algorithm, length, and bytes; `ipe_digest_free()`; `ipe_digest_audit()`.
- Dependencies/config: uses `hex2bin`, audit logging, and the `digest_info` shape from `digest.h`.
- Integration role: shared utility for policy parser, evaluator, and audit formatter.
- Risks/study notes: parser does not validate algorithm name against kernel hash registry here; odd-length hex is accepted via `(len + 1)/2` sizing and then left to `hex2bin()` behavior.

## `sources/bpf-next/security/ipe/digest.h`
- Purpose: digest value type and helper declarations for IPE.
- Important symbols: `struct digest_info { alg, digest, digest_len }` and APIs for parse/free/audit/eval.
- Dependencies/config: includes audit and `policy.h`.
- Integration role: common value object for dm-verity/fs-verity policy properties and runtime integrity blobs.
- Risks/study notes: members are `const` pointers, but ownership is actually managed manually by `ipe_digest_free()`; callers must understand the allocation convention.

## `sources/bpf-next/security/ipe/eval.c`
- Purpose: builds evaluation context and runs policy matching for IPE events.
- Important symbols: global `ipe_active_policy`, `success_audit`, `enforce`; context builders `ipe_build_eval_ctx()` and helper builders for superblock/bdev/inode blobs; property evaluators `evaluate_*`; `ipe_evaluate_event()` selects matched rule, per-op default, or global default and audits the decision.
- Dependencies/config: deeply shaped by `CONFIG_IPE_PROP_DM_VERITY`, `CONFIG_IPE_PROP_DM_VERITY_SIGNATURE`, `CONFIG_IPE_PROP_FS_VERITY`, and `CONFIG_IPE_PROP_FS_VERITY_BUILTIN_SIG`; uses RCU, fs-verity APIs, and `hash_algo_name[]`/`hash_digest_size[]`.
- Integration role: policy engine invoked by LSM hooks.
- Risks/study notes: `fsverity_get_digest()` handling is non-obvious and worth double-checking because the current `if (!fsverity_get_digest(...)) return false;` depends on that API’s return convention; policy evaluation is first-match per rule list, then defaults.

## `sources/bpf-next/security/ipe/eval.h`
- Purpose: shared evaluation-state definitions for IPE.
- Important symbols: `IPE_EVAL_CTX_INIT`, globals `ipe_active_policy`, `success_audit`, `enforce`; blob structs `ipe_superblock`, optional `ipe_bdev`, optional `ipe_inode`; `struct ipe_eval_ctx`; `enum ipe_match`.
- Dependencies/config: conditional members follow property configs, so blob sizes and context contents are build-dependent.
- Integration role: contract between hook collection, policy evaluator, and LSM blob allocation code.
- Risks/study notes: context fields are sparse by design; when a feature is compiled out, matching helpers fall back to false rather than “not applicable.”

## `sources/bpf-next/security/ipe/fs.c`
- Purpose: creates top-level `securityfs` control nodes for IPE and implements writes/reads for `success_audit`, `enforce`, and `new_policy`.
- Important symbols: `setaudit()/getaudit()`, `setenforce()/getenforce()`, `new_policy()`, `ipe_init_securityfs()`, globals `root` and `policy_root`.
- Dependencies/config: requires `securityfs`, `CAP_MAC_ADMIN`, policy creation helpers, and audit functions.
- Integration role: runtime control plane for enabling permissive mode, success auditing, and deploying new policies.
- Risks/study notes: `new_policy()` treats uploaded content as plaintext by calling `ipe_new_policy(NULL, 0, copy, len)`, so signed-vs-unsigned interpretation depends on `ipe_new_policy()` semantics; failures audit `ERR_PTR(rc)` rather than partial objects.

## `sources/bpf-next/security/ipe/fs.h`
- Purpose: declarations for policy-specific securityfs node management.
- Important symbols: exported `policy_root`, `ipe_new_policyfs_node()`, `ipe_del_policyfs_node()`.
- Dependencies/config: depends on `policy.h`.
- Integration role: boundary between top-level fs init and per-policy directory implementation.
- Risks/study notes: `policy_root` is marked `__ro_after_init`, so per-policy operations can create/remove children but not replace the root pointer.

## `sources/bpf-next/security/ipe/hooks.c`
- Purpose: concrete LSM hook implementations and integrity-blob mutation hooks for IPE.
- Important symbols: execution-path hooks `ipe_bprm_check_security()`, `ipe_bprm_creds_for_exec()`, `ipe_mmap_file()`, `ipe_file_mprotect()`; kernel object hooks `ipe_kernel_read_file()`, `ipe_kernel_load_data()`, `ipe_unpack_initramfs()`; optional blob mutators `ipe_bdev_setintegrity()`, `ipe_bdev_free_security()`, `ipe_inode_setintegrity()`.
- Dependencies/config: depends on VFS, LSM hook enums, dm-verity digest type, fs-verity, and IPE eval/digest helpers.
- Integration role: translates kernel events and integrity callbacks into `ipe_eval_ctx` plus persistent blob state.
- Risks/study notes: kernel read/load enum mappings must stay synchronized with policy op names; unknown enum values emit `WARN()` and fall back to `IPE_OP_INVALID`, which then uses defaults in the evaluator.

## `sources/bpf-next/security/ipe/hooks.h`
- Purpose: public hook prototypes and IPE hook enum definitions.
- Important symbols: `enum ipe_hook_type`, hook prototypes, and optional blob-integrity setters behind config guards.
- Dependencies/config: includes fs, binfmt, security, block, and fs-verity headers because prototypes are kernel-hook-shaped.
- Integration role: shared declarations used by `ipe.c` to register hooks and by other IPE translation units.
- Risks/study notes: `IPE_HOOK_INVALID` is just `__IPE_HOOK_MAX`; code generally assumes only real hook values are passed to audit/eval.

## `sources/bpf-next/security/ipe/ipe.c`
- Purpose: top-level IPE LSM registration and blob-layout definition.
- Important symbols: global `ipe_enabled`; `ipe_blobs` sizing table; `ipe_lsmid`; accessors `ipe_sb()`, optional `ipe_bdev()`, optional `ipe_inode()`; hook table `ipe_hooks[]`; `ipe_init()` and `DEFINE_LSM(ipe)`.
- Dependencies/config: LSM framework, `uapi/linux/lsm.h`, optional blob sizes keyed by property configs, and generated `ipe_boot_policy`.
- Integration role: entry point that enables the LSM, registers hooks, and loads the built-in boot policy into `ipe_active_policy`.
- Risks/study notes: blob accessors compute offsets from `s_security`/`bd_security`/`i_security` using `ipe_blobs` sizes, so layout correctness is critical; built-in boot policy load failures abort LSM init.

## `sources/bpf-next/security/ipe/ipe.h`
- Purpose: small public header for IPE-wide helpers and globals.
- Important symbols: `pr_fmt("ipe: ...")`, `ipe_sb()`, optional `ipe_bdev()`, optional `ipe_inode()`, `ipe_init_securityfs()`, `ipe_enabled`.
- Dependencies/config: includes `linux/lsm_hooks.h` and uses config guards for optional blob helpers.
- Integration role: lightweight include used across IPE implementation files.
- Risks/study notes: blob accessor declarations reflect only features compiled in, so code must stay within matching `#ifdef` blocks.

## `sources/bpf-next/security/ipe/policy.c`
- Purpose: owns `ipe_policy` object lifecycle, PKCS7 verification, policy activation, and in-place policy updates.
- Important symbols: `DEFINE_MUTEX(ipe_policy_lock)`; `ver_to_u64()` for monotonic version comparisons; `ipe_free_policy()`; `set_pkcs7_data()` callback used by PKCS7 verification; `ipe_new_policy()`, `ipe_update_policy()`, `ipe_set_active_pol()`.
- Dependencies/config: verification subsystem (`verify_pkcs7_signature()`), optional secondary/platform keyring verification, RCU for active-policy swaps, and parser/fs/audit code.
- Integration role: control-plane core for new policy creation, signed policy validation, and active-policy replacement.
- Risks/study notes: unsigned policies store a duplicated plaintext string while signed policies point `text` into verified PKCS7 payload memory; update requires same policy name and strictly increasing version.

## `sources/bpf-next/security/ipe/policy.h`
- Purpose: defines IPE policy model types and management APIs.
- Important symbols: enums `ipe_op_type`, `ipe_action_type`, `ipe_prop_type`; `ipe_prop`, `ipe_rule`, `ipe_op_table`, `ipe_parsed_policy`, `ipe_policy`; APIs `ipe_new_policy()`, `ipe_free_policy()`, `ipe_update_policy()`, `ipe_set_active_pol()`.
- Dependencies/config: depends on kernel list/fs/types.
- Integration role: structural schema shared by parser, evaluator, audit, fs, and boot-policy loading.
- Risks/study notes: operation/property enum ordering must match parser token tables and audit name arrays; `ipe_policy.policyfs` couples data model to securityfs exposure.

## `sources/bpf-next/security/ipe/policy_fs.c`
- Purpose: implements per-policy `securityfs` directories and nodes for reading metadata/content and controlling activation, update, and deletion.
- Important symbols: read handlers for `pkcs7`, `policy`, `name`, `version`; write/read handlers for `active`; `update_policy()`, `delete_policy()`; `policy_subdir[]`; `ipe_new_policyfs_node()` and `ipe_del_policyfs_node()`.
- Dependencies/config: uses inode locking, `policy_root`, active-policy RCU pointer, policy lock, and policy lifecycle helpers.
- Integration role: object-specific control plane under `securityfs/ipe/policies/<name>/`.
- Risks/study notes: update path always treats uploaded data as PKCS7 by calling `ipe_update_policy(root, NULL, 0, copy, len)`; delete refuses removal of the currently active policy and nulls `i_private` before RCU grace-period cleanup.

## `sources/bpf-next/security/ipe/policy_parser.c`
- Purpose: parses plaintext IPE policy syntax into `ipe_parsed_policy`.
- Important symbols: `new_parsed_policy()`, comment/whitespace preprocessors, `parse_version()`, `parse_header()`, `parse_operation()`, `parse_action()`, `parse_property()`, `parse_rule()`, `validate_policy()`, `ipe_parse_policy()`, `ipe_free_parsed_policy()`.
- Dependencies/config: token matching via `linux/parser.h`; digest parsing for roothash/fsverity properties.
- Integration role: textual policy frontend for boot policy, new policy uploads, and verified PKCS7 contents.
- Risks/study notes: header order is strict (`policy_name` then `policy_version`); rules require operation/properties followed by trailing action token; defaults are validated so every op must have a table default unless a global default exists.

## `sources/bpf-next/security/ipe/policy_parser.h`
- Purpose: parser API declarations.
- Important symbols: `ipe_parse_policy()` and `ipe_free_parsed_policy()`.
- Dependencies/config: implicitly depends on `struct ipe_policy` / `struct ipe_parsed_policy` definitions from included translation units.
- Integration role: minimal interface used by policy lifecycle code.
- Risks/study notes: header does not include `policy.h` itself, so include ordering matters in users.

## `sources/bpf-next/security/ipe/policy_tests.c`
- Purpose: KUnit coverage for IPE parser acceptance/rejection behavior.
- Important symbols: `policy_case` table with valid/invalid examples; parameterized `ipe_parser_unsigned_test()`; `ipe_parser_widestring_test()`; suite registration `kunit_test_suite(ipe_parser_test_suite)`.
- Dependencies/config: KUnit, `ipe_new_policy()`, and parser-related structures.
- Integration role: regression net for grammar edge cases such as comments, whitespace, bad versions, ordering errors, double defaults, invalid digest syntax, embedded NUL truncation, and wide-string rejection.
- Risks/study notes: tests are mostly error-handling oriented rather than semantic matching correctness; they document accepted policy language better than comments do.

## `sources/bpf-next/security/keys/Kconfig`
- Purpose: configuration surface for the kernel key retention subsystem and optional key types/features.
- Important symbols/config: `KEYS` root option; request cache, persistent keyrings, `BIG_KEYS`, `TRUSTED_KEYS`, `ENCRYPTED_KEYS`, optional user-provided decrypted data, DH operations, and key notifications.
- Dependencies/config: feature options select crypto primitives and related subsystems such as `TMPFS`, `WATCH_QUEUE`, `CRYPTO_DH`, `CRYPTO_KDF800108_CTR`.
- Integration role: determines which key types/syscalls/build directories are compiled and what crypto helpers are available.
- Risks/study notes: `USER_DECRYPTED_DATA` materially changes encrypted-key security posture by allowing caller-supplied plaintext key material.

## `sources/bpf-next/security/keys/Makefile`
- Purpose: object build map for the keys subsystem.
- Important symbols/config: core objects (`key.o`, `keyring.o`, `keyctl.o`, etc.), compat/DH/proc/sysctl/persistent additions, and optional subdirectories for trusted/encrypted keys.
- Dependencies/config: driven by `CONFIG_COMPAT`, `CONFIG_PROC_FS`, `CONFIG_PERSISTENT_KEYRINGS`, `CONFIG_KEY_DH_OPERATIONS`, `CONFIG_ASYMMETRIC_KEY_TYPE`, `CONFIG_BIG_KEYS`, `CONFIG_TRUSTED_KEYS`, `CONFIG_ENCRYPTED_KEYS`.
- Integration role: build-time composition of the key management subsystem.
- Risks/study notes: compat object selection is split between `compat-obj-*` and `obj-*`, so DH compat support only appears when both compat and DH configs align.

## `sources/bpf-next/security/keys/big_key.c`
- Purpose: implements the `big_key` key type for large payloads, storing small values in memory and large values in encrypted shmem files.
- Important symbols: `struct big_key_payload`; `BIG_KEY_FILE_THRESHOLD`; `key_type_big_key`; lifecycle ops `big_key_preparse()`, `big_key_free_preparse()`, `big_key_revoke()`, `big_key_destroy()`, `big_key_update()`, `big_key_read()`, `big_key_describe()`.
- Dependencies/config: shmem helpers, ChaCha20-Poly1305, random key generation, generic key instantiation, and key payload quota APIs.
- Integration role: scalable key payload storage with swappable backing for large blobs.
- Risks/study notes: file-backed content is encrypted with a per-key random key and fixed zero nonce, safe only because a fresh random key is used and updates recreate payload state; revoke truncates backing file to zero for large payloads.

## `sources/bpf-next/security/keys/compat.c`
- Purpose: 32-bit compatibility syscall dispatcher for `keyctl()` on 64-bit kernels.
- Important symbols: `COMPAT_SYSCALL_DEFINE5(keyctl, ...)` switch over `KEYCTL_*` commands, mapping compat pointers through `compat_ptr()` where needed.
- Dependencies/config: general keyctl internal entry points from `internal.h`, plus `CONFIG_COMPAT`.
- Integration role: syscall ABI shim preserving keyctl functionality for compat tasks.
- Risks/study notes: command-specific argument interpretation is manual and brittle; unsupported commands default to `-EOPNOTSUPP`.

## `sources/bpf-next/security/keys/compat_dh.c`
- Purpose: compat-layer adapter for DH/KDF keyctl parameters.
- Important symbols: `compat_keyctl_dh_compute()` copies `compat_keyctl_kdf_params`, expands pointer fields with `compat_ptr()`, and forwards to `__keyctl_dh_compute()`.
- Dependencies/config: `internal.h` and `copy_from_user()`.
- Integration role: special-case ABI translation for DH/KDF operations that contain embedded pointers.
- Risks/study notes: if no KDF is provided, it bypasses structure translation entirely; spare bytes are copied through and later validated by core DH code.

## `sources/bpf-next/security/keys/dh.c`
- Purpose: implements DH shared-secret generation and optional SP800-108 CTR KDF on top of user-stored key payloads.
- Important symbols: `dh_data_from_key()` extracts key bytes from `user` keys only; `kdf_alloc()/kdf_dealloc()`; `keyctl_dh_compute_kdf()`; `__keyctl_dh_compute()` and `keyctl_dh_compute()`.
- Dependencies/config: crypto KPP/DH/KDF/hash APIs, usercopy, scatterlists, `key_type_user`, and `CONFIG_KEY_DH_OPERATIONS`.
- Integration role: backend for `KEYCTL_DH_COMPUTE`, including raw shared secret or derived output modes.
- Risks/study notes: only `user` keys are accepted for prime/base/private inputs; buffer length semantics differ between raw and KDF modes; `otherinfo` is concatenated to the DH secret before KDF, matching documented SP800-56A flow in comments.

## `sources/bpf-next/security/keys/encrypted-keys/Makefile`
- Purpose: build map for the encrypted-keys subsystem.
- Important symbols/config: `encrypted-keys-y := encrypted.o ecryptfs_format.o` plus trusted-master-key support via `masterkey_trusted.o` when configs align.
- Dependencies/config: driven by `CONFIG_ENCRYPTED_KEYS` and `CONFIG_TRUSTED_KEYS`.
- Integration role: bundles the encrypted key type and its eCryptfs/trusted-key helpers.
- Risks/study notes: the `masterkey-*` variable composition is slightly non-obvious; it conditionally links trusted-master support for built-in and module combinations.

## `sources/bpf-next/security/keys/encrypted-keys/ecryptfs_format.c`
- Purpose: helper routines for formatting encrypted keys as eCryptfs auth tokens.
- Important symbols: `ecryptfs_get_auth_tok_key()`, `ecryptfs_get_versions()`, `ecryptfs_fill_auth_tok()`.
- Dependencies/config: `linux/ecryptfs.h` structures and constants; exported symbols suggest reuse outside this directory.
- Integration role: adapts encrypted-key payloads to the on-kernel eCryptfs token format.
- Risks/study notes: hash algorithm is hardcoded to SHA-512 in a TODO-noted path; some auth token fields are intentionally left for later kernel-side initialization/encryption.

## `sources/bpf-next/security/keys/encrypted-keys/ecryptfs_format.h`
- Purpose: declarations/constants for eCryptfs-format helpers.
- Important symbols: `PGP_DIGEST_ALGO_SHA512`, plus function prototypes.
- Dependencies/config: depends on `linux/ecryptfs.h`.
- Integration role: shared header between `encrypted.c` and any other eCryptfs-integrated key code.
- Risks/study notes: constant mirrors PGP digest numbering, so correctness depends on external convention.

## `sources/bpf-next/security/keys/encrypted-keys/encrypted.c`
- Purpose: implements the `encrypted` key type, supporting new/load/update flows, optional eCryptfs/enc32 formats, master keys from trusted/user key types, AES-CBC encryption, and HMAC integrity.
- Important symbols: command/format token parsers (`datablob_parse()`), `encrypted_key_alloc()`, `encrypted_init()`, `encrypted_key_decrypt()`, `derived_key_encrypt()/decrypt()`, HMAC helpers, `request_master_key()`, key-type ops `encrypted_instantiate()`, `encrypted_update()`, `encrypted_read()`, `encrypted_destroy()`, and `key_type_encrypted`.
- Dependencies/config: crypto AES/SHA-256/skcipher, trusted/user key types, optional `CONFIG_USER_DECRYPTED_DATA`, eCryptfs helpers, RCU payload replacement, and random bytes.
- Integration role: user-facing encrypted key material container whose at-rest representation is wrapped by a trusted or user master key.
- Risks/study notes: security behavior changes materially when `user_decrypted_data` is enabled; format strings and datablob layout are ABI-like; HMAC verification can intentionally exclude the format field in one compatibility path (`format == NULL` case), worth studying when analyzing backward compatibility.

## `sources/bpf-next/security/keys/encrypted-keys/encrypted.h`
- Purpose: shared declarations and debug helpers for encrypted keys.
- Important symbols: `request_trusted_key()` declaration/stub and `ENCRYPTED_DEBUG` gated dump helpers for master key, plaintext, ciphertext, and HMAC.
- Dependencies/config: behavior depends on trusted-keys being built in or as module alongside encrypted keys.
- Integration role: small bridge between encrypted-key core and trusted-key support.
- Risks/study notes: debug helpers are compiled out by default; the trusted-key request stub returns `-EOPNOTSUPP`, so encrypted-key runtime behavior can degrade by config rather than missing symbol.

## `sources/bpf-next/security/keys/encrypted-keys/masterkey_trusted.c`
- Purpose: retrieves plaintext master key bytes from the trusted-key type for use by encrypted keys.
- Important symbols: `request_trusted_key()`.
- Dependencies/config: `key_type_trusted`, `struct trusted_key_payload`, and caller-managed semaphore lifecycle.
- Integration role: trusted-key backend for `encrypted` keys when master descriptors start with `trusted:`.
- Risks/study notes: function returns with `tkey->sem` still read-locked and expects caller to `up_read()`/`key_put()`, an important ownership convention.

## `sources/bpf-next/security/keys/gc.c`
- Purpose: garbage collector for keys, expired links, and dead key types.
- Important symbols: `key_gc_delay`, worker/timer `key_gc_work` and `key_gc_timer`, dead-type marker `key_type_dead`, flags `KEY_GC_*`, `key_schedule_gc()`, `key_set_expiry()`, `key_schedule_gc_links()`, `key_gc_keytype()`, `key_gc_unused_keys()`, and `key_garbage_collector()`.
- Dependencies/config: key serial RB tree, keyring GC helpers, RCU, timers, workqueues, and watch notifications.
- Integration role: deferred cleanup engine that decouples key reference drops, expiry, keytype unregistration, and link reaping from fast paths.
- Risks/study notes: dead-keytype reaping is a multi-pass state machine; correctness depends on RCU grace periods between link cleanup and payload destruction; many paths intentionally drop/reacquire the serial-tree lock mid-scan.

## `sources/bpf-next/security/keys/internal.h`
- Purpose: private umbrella header for the keys subsystem.
- Important symbols: debug macros `kenter/kleave/kdebug`; `struct key_user`; subsystem-global trees/locks/quotas; many internal prototypes for key lookup/linking/search, GC, permissions, request-key auth, keyctl operations, DH, asymmetric pkey ops, and helper `key_is_dead()`.
- Dependencies/config: extensive kernel scheduling/cred/mm/watch_queue/compat infrastructure and many `CONFIG_*` feature guards.
- Integration role: binds the subsystem together across translation units with shared types and function declarations.
- Risks/study notes: this file is the best map of subsystem internals; many inline stubs collapse features to `-EOPNOTSUPP`, so build config strongly alters available behavior.

## `sources/bpf-next/security/keys/key.c`
- Purpose: central implementation of key object allocation, quotas, serial assignment, instantiation, update, revocation, invalidation, lookup, key-type registration, and core create/update APIs.
- Important symbols: globals `key_jar`, `key_serial_tree`, quota knobs, `key_user_lookup()/put()`, `key_alloc_serial()`, `key_alloc()`, `key_payload_reserve()`, `__key_instantiate_and_link()`, `key_instantiate_and_link()`, `key_reject_and_link()`, `key_put()`, `key_lookup()`, `key_type_lookup()/put()`, `__key_create_or_update()`, `key_create_or_update()`, `key_create()`, `key_update()`, `key_revoke()`, `key_invalidate()`, `generic_key_instantiate()`, `register_key_type()`, `unregister_key_type()`, `key_init()`.
- Dependencies/config: key internals, security hooks, RB trees, quotas, RCU-style payload publication, and request-key/keyring helpers.
- Integration role: ownership and lifecycle hub for all key types and keyrings in the subsystem.
- Risks/study notes: quotas are tracked per `key_user`; serials are randomized then inserted into an RB tree; instantiation is serialized by `key_construction_mutex`; many APIs transfer subtle ownership/locking obligations, especially around preparsed payloads and linked key creation.
