## `sources/bpf-next/security/integrity/ima/Kconfig`
- Defines the build-time feature surface for IMA: core enablement, default template/hash selection, runtime policy mutation, appraisal, keyrings, kexec list carryover, and secure/trusted boot behavior.
- Core knobs with large behavioral impact are `IMA_MEASURE_PCR_IDX` (default PCR 10), `IMA_DEFAULT_TEMPLATE` (`ima-ng` or `ima-sig`), `IMA_DEFAULT_HASH`, `IMA_APPRAISE*`, `IMA_KEXEC`, `IMA_DISABLE_HTABLE`, and `IMA_KEXEC_EXTRA_MEMORY_KB`.
- Dependencies tie IMA to TPM, crypto, audit, securityfs, asymmetric key support, and selected LSMs; many options are conditional on built-in crypto algorithms (`CRYPTO_SHA256=y`, etc.), not modules.
- Integration role: this file determines which `.c` units are compiled, whether policy can be read/written, whether signatures or modsig are accepted, and whether boot-time architecture policy or X.509 loading is active.
- Risks/study notes: many options can make a system unbootable or break module/firmware/kexec loading if signatures are required but keys or signatures are absent; `IMA_WRITE_POLICY` changes policy semantics from one-shot to append-only FIFO evaluation.

## `sources/bpf-next/security/integrity/ima/Makefile`
- Assembles the IMA subsystem from a fixed core plus feature-gated objects.
- `ima-y` contains the baseline runtime: fs exposure, queueing, init, main hook logic, crypto, API, policy, and templates.
- Optional objects map directly to Kconfig features: appraisal, modsig, kexec, blacklist keyring, asymmetric key measurement, queued key handling, and EFI secure-boot policy.
- Integration role: this is the concrete link between Kconfig and runtime behavior; `obj-$(CONFIG_IMA) += ima.o ima_iint.o` produces the main subsystem and the inode-integrity cache support.
- Study note: `ima_kexec.o` is compiled on `CONFIG_HAVE_IMA_KEXEC`, but some functions inside it are further gated by `CONFIG_IMA_KEXEC`.

## `sources/bpf-next/security/integrity/ima/ima.h`
- Central internal header for IMA types, flags, globals, and cross-file APIs.
- Important data structures are `ima_event_data`, `ima_template_field`, `ima_template_desc`, `ima_template_entry`, `ima_queue_entry`, `ima_iint_cache`, and `ima_h_table`. `ima_iint_cache` is the per-inode state carrier for collected hash, appraisal statuses, PCR tracking, and atomic flags.
- Important global state includes `ima_policy_flag`, `ima_hash_algo`, `ima_tpm_chip`, `ima_algo_array`, `ima_measurements`, `ima_htable`, and `ima_canonical_fmt`.
- Integration role: encodes the contract among policy evaluation, measurement collection, template serialization, queueing, TPM extension, appraisal, key measurement, and LSM hooks.
- Risks/study notes: many behaviors are encoded as bitfields (`IMA_*` flags and submasks), so reading call sites requires tracking both “requested action” and “done/cache state”; `measured_pcrs` is bit-based, so PCR indices must stay within the storage width.

## `sources/bpf-next/security/integrity/ima/ima_api.c`
- Implements core template lifecycle and the public measurement-side helpers used by the main hook path.
- Key symbols: `ima_alloc_init_template()` allocates a flexible `ima_template_entry` and per-bank digests; `ima_store_template()` hashes template fields and hands the entry to the queue/TPM layer; `ima_add_violation()` emits zero-hash list entries for integrity violations.
- `ima_collect_measurement()` is the main hash collector: it tracks inode change state via `STATX_CHANGE_COOKIE` or `i_version`, supports fs-verity digests, handles buffer-vs-file hashing, caches the result in `iint->ima_hash`, and treats `O_DIRECT` specially.
- `ima_store_measurement()` guards against duplicate PCR storage unless a modsig forces an additional entry; `ima_audit_measurement()` writes `AUDIT_INTEGRITY_RULE`; `ima_d_path()` prefers absolute path but falls back safely to a copied filename.
- Risks/study notes: collection tolerates `-EBADF` and `-EINVAL` as “temporary/limited” failures in some paths, so callers must interpret return codes carefully; modsig collection is intentionally decoupled from ordinary file digest collection.

## `sources/bpf-next/security/integrity/ima/ima_appraise.c`
- Implements appraisal-side logic: boot parameter parsing, xattr interpretation, signature/hash verification, metadata change hooks, and xattr update/reset behavior.
- Important symbols: `ima_appraise_parse_cmdline()`, `is_ima_appraise_enabled()`, `ima_must_appraise()`, `ima_get_hash_algo()`, `ima_read_xattr()`, `ima_appraise_measurement()`, and `ima_update_xattr()`.
- Verification flow combines EVM validation of `security.ima`, then either raw hash comparison (`IMA_XATTR_DIGEST*`), IMA signature verification (`EVM_IMA_XATTR_DIGSIG`, `IMA_VERITY_DIGSIG`), or optional appended modsig verification. Cache status is stored per hook type via `ima_set_cache_status()` and `ima_cache_flags()`.
- Integration role: installs appraisal-related LSM hooks for xattr/ACL/setattr mutation and feeds results back into `ima_iint_cache` so later opens/mmap/exec paths know whether to re-appraise.
- Risks/study notes: secure boot can override `ima_appraise=` runtime attempts; fix mode may rewrite `security.ima` for unhasigned hashes but intentionally will not replace digital signatures; unverifiable-signature handling is sensitive to superblock flags and policy bits.

## `sources/bpf-next/security/integrity/ima/ima_asymmetric_keys.c`
- Measures asymmetric key payloads when keys are created or updated.
- `ima_post_key_create_or_update()` filters to `key_type_asymmetric`, rejects empty payloads, optionally queues keys for deferred handling, otherwise measures payload bytes with `process_buffer_measurement()`.
- The keyring name (`keyring->description`) is used both as the IMA event name and as `func_data` for `KEY_CHECK` policy matching.
- Integration role: hooks key-management activity into IMA’s policy-driven buffer measurement path, enabling measurement of `.builtin_trusted_keys`, `.ima`, and similar keyrings.
- Risk/study note: this path only measures, never appraises; behavior can change depending on whether custom policy has loaded yet and whether queued-key mode is active.

## `sources/bpf-next/security/integrity/ima/ima_crypto.c`
- Provides hashing and TPM-bank crypto setup for file hashes, buffer hashes, template digests, and boot aggregate.
- Key init symbols are `ima_init_crypto()`, `ima_init_ima_crypto()`, `ima_alloc_tfm()`, and the global `ima_algo_array`, `ima_sha1_idx`, `ima_hash_algo_idx`, `ima_extra_slots`. The design supports TPM bank agility plus forced availability of SHA1 and the configured default hash.
- `ima_calc_file_hash()` rejects `O_DIRECT`, may reopen unreadable files read-only, and computes via `integrity_kernel_read()`. `ima_calc_field_array_hash()` hashes template serialization, including special handling for classic `ima` templates and canonical little-endian encoding.
- `ima_calc_boot_aggregate()` picks a suitable TPM bank, preferring the current IMA hash, then SHA256, then SHA1, and includes PCR 8-9 only for non-SHA1 aggregates.
- Risks/study notes: unknown TPM algorithms (`HASH_ALGO__LAST`) are carried using padded SHA1 digest semantics; boot aggregate failure returns `0` in one error branch after logging, so callers must read the contract rather than infer standard errno-only behavior.

## `sources/bpf-next/security/integrity/ima/ima_efi.c`
- Supplies architecture-specific policy rules for secure boot environments.
- `sb_arch_rules[]` conditionally appraises `KEXEC_KERNEL_CHECK`, `MODULE_CHECK`, and optionally `POLICY_CHECK`, while always measuring kexec kernel and modules.
- `arch_get_ima_policy()` activates these rules only when `CONFIG_IMA_ARCH_POLICY` is enabled and `arch_get_secureboot()` reports true; it also forcibly enables module and kexec signature enforcement.
- Integration role: `ima_policy.c` imports these strings at boot and converts them into `ima_rule_entry` instances with highest priority for both default and custom policy contexts.
- Study note: behavior depends on other signature subsystems (`CONFIG_KEXEC_SIG`, `CONFIG_MODULE_SIG`, machine keyring support), so the actual rule set is compile-time variable.

## `sources/bpf-next/security/integrity/ima/ima_fs.c`
- Exposes IMA state and policy control through `securityfs`.
- Important user-facing files are binary/ascii runtime measurement lists per TPM/hash bank, legacy symlinks to SHA1 views, `runtime_measurements_count`, `violations`, and `policy`.
- Key runtime functions: `ima_measurements_show()` and `ima_ascii_measurements_show()` serialize list entries; `ima_write_policy()` accepts either inline rules or an absolute path to a policy file; `ima_release_policy()` validates and commits or discards pending policy updates.
- Integration role: this is the administrative surface for attestation consumers and policy management. It depends on `ima_measurements`, `ima_htable`, the template layer, and the policy parser.
- Risks/study notes: writes are single-shot per open and serialized via `ima_write_mutex` plus `IMA_FS_BUSY`; policy file semantics differ with `CONFIG_IMA_WRITE_POLICY`/`CONFIG_IMA_READ_POLICY`; measurement list iteration assumes append-only growth and uses RCU patterns accordingly.

## `sources/bpf-next/security/integrity/ima/ima_iint.c`
- Manages allocation, lookup, initialization, and freeing of `ima_iint_cache`, the per-inode integrity cache stored in the LSM inode blob.
- `ima_iint_find()` returns the cache only for `IS_IMA(inode)` inodes. `ima_inode_get()` lazily allocates from `ima_iint_cache`, initializes status/hash/flags, sets `S_IMA`, and stores the pointer in `inode->i_security`.
- `ima_iint_lockdep_annotate()` assigns mutex lock classes by stack depth to avoid false positives on layered filesystems such as overlayfs.
- Integration role: nearly every measurement/appraisal path depends on this cache to avoid recomputation and to track per-hook appraisal state, change notifications, and PCR coverage.
- Study note: freeing happens via the LSM `inode_free_security_rcu` hook, not synchronously with inode teardown.

## `sources/bpf-next/security/integrity/ima/ima_init.c`
- Performs runtime subsystem initialization after LSM hook registration.
- `ima_init()` gets the default TPM, initializes the IMA keyring, crypto, templates, kexec restore, invalidation digests, boot aggregate, policy, securityfs, key queue, reboot notifier, and a critical-data measurement of `UTS_RELEASE`.
- `ima_add_boot_aggregate()` constructs the first measurement list entry using `boot_aggregate_name`, optionally hashing TPM PCR state and storing it into the configured measure PCR.
- Optional `ima_load_x509()` temporarily masks appraisal policy while loading the configured `.ima` certificate and EVM key.
- Risks/study notes: boot aggregate is intended to be first in the measurement list; initialization ordering matters because later subsystems assume template/crypto/policy state already exists.

## `sources/bpf-next/security/integrity/ima/ima_kexec.c`
- Handles exporting the measurement list to a new kernel and restoring a previous list after soft reboot.
- Important symbols: `ima_add_kexec_buffer()` reserves a kexec segment sized from `ima_get_binary_runtime_size()` plus configurable extra memory; `ima_dump_measurement_list()` serializes current entries with an `ima_kexec_hdr`; `ima_kexec_post_load()` maps the segment so it can be updated at reboot time.
- `ima_measure_kexec_event()` records critical-data snapshots about segment size and measurement count during `kexec_load` and `kexec_execute`. `ima_load_kexec_buffer()` restores an inherited list through `ima_restore_measurement_list()`.
- `ima_validate_range()` sanity-checks inherited physical memory ranges, using `pfn_range_is_mapped()` on x86 or `page_is_ram()` elsewhere.
- Risks/study notes: buffer sizing/overflow handling is explicit but conservative; the kexec update path depends on reboot notification timing and skips crash kernels; the feature splits between `CONFIG_IMA_KEXEC` and `CONFIG_HAVE_IMA_KEXEC`.

## `sources/bpf-next/security/integrity/ima/ima_main.c`
- Main orchestration file: parses boot params, registers LSM hooks, drives file/buffer measurement/appraisal/audit, and exports hash query helpers.
- `process_measurement()` is the central file-based state machine. It resolves policy via `ima_get_action()`, obtains `iint`, handles read/write violations, reacts to inode/xattr/metadata changes, reads xattrs/modsigs, collects hashes, stores measurements, appraises, audits, and enforces write denial for signed files.
- LSM hook implementations include exec/mmap/open/tmpfile/mknod/read-file/load-data paths, plus `process_buffer_measurement()` for key, kexec cmdline, and critical-data measurement. Exported APIs are `ima_file_hash()`, `ima_inode_hash()`, and `ima_measure_critical_data()`.
- Integration role: this is the glue among policy, appraisal, queueing, templates, crypto, and audit subsystems, and it installs the main `DEFINE_LSM(ima)` registration.
- Risks/study notes: the logic is heavily stateful and lock-sensitive (`inode_lock`, `iint->mutex`, atomic bits); appraisal enforcement returns `-EACCES` only at the outer boundary even when internal helpers return integrity status codes; `ima_hash=` and template selection interact, especially for the legacy `ima` template.

## `sources/bpf-next/security/integrity/ima/ima_modsig.c`
- Adds support for module-style appended signatures as an appraisal source and measurement template field source.
- `struct modsig` stores parsed PKCS#7 state, detached-data digest metadata, and raw PKCS#7 bytes for template emission.
- `ima_read_modsig()` locates `MODULE_SIGNATURE_MARKER`, validates the trailer with `mod_check_sig()`, parses PKCS#7, and captures raw signature bytes. `ima_collect_modsig()` computes the digest over the file content excluding the appended signature.
- Integration role: appraisal paths can accept `appraise_type=imasig|modsig`; template logic can include `d-modsig` and `modsig` fields; blacklist checking can use the modsig digest.
- Risks/study notes: ordinary IMA file hashes include the appended signature, so modsig verification intentionally requires a separate digest path; templates with `modsig` but without `d-modsig` are warned about elsewhere because validation becomes incomplete.

## `sources/bpf-next/security/integrity/ima/ima_mok.c`
- Allocates the experimental IMA blacklist keyring at device init time.
- `ima_mok_init()` builds `.ima_blacklist` with a `restrict_link_by_builtin_trusted` restriction and stores the global pointer `ima_blacklist_keyring`.
- Integration role: when `CONFIG_IMA_BLACKLIST_KEYRING` is enabled, appraisal/blacklist logic can reject revoked IMA keys before consulting other keyrings.
- Risk/study note: failure paths call `panic()`, so this is intentionally non-optional once configured.

## `sources/bpf-next/security/integrity/ima/ima_policy.c`
- Implements default policy construction, runtime policy parsing, policy matching, LSM-rule refresh, and policy rendering.
- Important structures are `ima_rule_entry` and `ima_rule_opt_list`; important globals are `ima_policy_flag`, `ima_setxattr_allowed_hash_algorithms`, `ima_default_rules`, `ima_policy_rules`, `ima_temp_rules`, and the RCU pointer `ima_rules`.
- Boot-time defaults are assembled from built-in rule arrays (`dont_measure_rules`, default/original TCB measurement rules, appraise rules, secure boot rules, build-time appraisal rules, critical-data rules, architecture rules). Runtime updates parse textual policies via `ima_parse_rule()` / `ima_parse_add_rule()` and commit them with `ima_update_policy()`.
- `ima_match_policy()` is the main decision engine, matching func/mask/fs/user/group/LSM/template/PCR/hash-allowlist conditions and returning an action bitmask plus non-action flags. `ima_update_policy_flags()` derives fast-path global flags and the setxattr hash-allowlist.
- Risks/study notes: rule order matters and later rules do not necessarily override earlier matches because matching consumes an action mask progressively; `SETXATTR_CHECK` is intentionally restricted to a single active hash-allowlist policy for performance reasons; LSM-backed rules can go stale and are rebuilt on `LSM_POLICY_CHANGE`.

## `sources/bpf-next/security/integrity/ima/ima_queue.c`
- Owns the append-only measurement list, duplicate-digest hash table, PCR extension, and aggregate binary runtime size accounting.
- Key symbols: global `ima_measurements`, `ima_htable`, precomputed all-`0xff` `digests` for violation PCR invalidation, and `binary_runtime_size`.
- `ima_add_template_entry()` serializes measurement insertion under `ima_extend_list_mutex`, optionally rejects duplicates using the hash table, appends the entry, updates size counters, and extends the TPM PCR. `ima_restore_measurement_entry()` appends restored entries without PCR extension.
- Integration role: this is the persistence/attestation core behind every measurement event and the source of `runtime_measurements_count`/`violations`.
- Risks/study notes: measurement suspension during reboot prevents late appends once TPM shutdown prep begins; duplicate suppression is bypassable via `CONFIG_IMA_DISABLE_HTABLE`, which changes semantics and memory growth.

## `sources/bpf-next/security/integrity/ima/ima_queue_keys.c`
- Defers key measurements until policy is ready, then drains or discards the queue.
- Core state is `ima_process_keys`, protected `ima_keys` list, and a delayed work item that expires after `ima_key_queue_timeout` (5 minutes) if no custom policy arrives.
- `ima_queue_key()` copies payload and keyring name into `ima_key_entry`; `ima_process_queued_keys()` flips the subsystem into immediate-processing mode and either measures queued keys or frees them if the timer expired.
- Integration role: this prevents early boot key additions from being measured under the wrong policy before a custom IMA policy is loaded.
- Risks/study notes: after the timeout, queued keys are dropped rather than measured; queueing uses copied payload bytes, so memory pressure or large key material can matter during early boot.

## `sources/bpf-next/security/integrity/ima/ima_template.c`
- Manages template descriptors, builtin/custom template registration, template field lookup, initialization, and kexec measurement-list restoration parsing.
- Builtin templates include `ima`, `ima-ng`, `ima-sig`, `ima-buf`, `ima-modsig`, `evm-sig`, and a placeholder custom-format slot. `supported_fields[]` maps field IDs to field init/show handlers from `ima_template_lib`.
- Key APIs are `lookup_template_desc()`, `template_desc_init_fields()`, `ima_template_desc_current()`, `ima_template_desc_buf()`, `ima_template_has_modsig()`, `ima_init_template()`, and `ima_restore_measurement_list()`.
- Integration role: templates control both what gets hashed into PCRs and what userspace sees in ascii/binary measurement exports; buffer measurements default to the `ima-buf` template.
- Risks/study notes: the legacy `ima` template is special-cased and not restorable from kexec data; restoring unknown templates can dynamically register descriptor formats, but only after validating field IDs; template correctness directly affects modsig and fs-verity observability.
