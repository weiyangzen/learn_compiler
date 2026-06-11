## `sources/bpf-next/security/apparmor/policy_unpack.c`
Purpose: deserializes AppArmor’s packed userspace policy format into in-kernel `aa_profile`, `aa_policydb`, `aa_loaddata`, and related tables, then validates and optionally hashes/compresses the raw binary.

Important symbols/configuration:
- Low-level stream walkers: `aa_inbounds`, `aa_unpack_u16_chunk`, `aa_unpack_X`, `aa_unpack_nameX`, `aa_unpack_u32/u64/blob/str/strdup/array`.
- Higher-level decoders: `unpack_pdb`, `unpack_profile`, `unpack_tags`, `unpack_strs_table`, `unpack_rlimits`, `unpack_secmark`, `unpack_xattrs`.
- Validation: `verify_header`, `verify_tags`, `verify_dfa_accept_index`, `verify_perm`, `verify_perms`, `verify_profile`.
- Load-data lifecycle: `aa_loaddata_alloc`, `aa_rawdata_eq`, `aa_loaddata_kref`, `aa_ploaddata_kref`, `compress_loaddata`.
- Behavior is gated by globals like `aa_g_hash_policy`, `aa_g_export_binary`, `aa_g_rawdata_compression_level`, `aa_g_paranoid_load`; zstd compression is compiled under `CONFIG_SECURITY_APPARMOR_EXPORT_BINARY`.

Dependencies:
- Uses AppArmor internals from `policy.h`, `match.h`, `policy_compat.h`, `file.h`, `signal.h`, audit helpers, DFA unpacking, hash calculation, and filesystem rawdata export hooks.
- Relies on kernel allocators, workqueues, rhashtable, little-endian unaligned helpers, and zstd.

Integration role:
- `aa_unpack()` is the entry point for loading one or more profiles from a binary blob; it verifies headers, decodes each profile, verifies final consistency, computes per-profile/rawdata hashes, and optionally compresses exported rawdata.
- Error handling is tightly integrated with AppArmor audit via `audit_iface()` and position-aware offsets.

Risks:
- Parser correctness depends on careful rollback of `e->pos`; malformed inputs can trigger many partial-parse paths.
- Policy compatibility is split across unpack and `aa_compat_map_*` fixups, so behavior depends on stream version and missing tables.
- A notable dereference risk is in `unpack_pdb()`: `if (pdb->perms && !pdb->dfa->tables[YYTD_ID_ACCEPT2])` assumes `pdb->dfa` exists after optional-DFA handling.
- Tag/string-table verification is nontrivial; off-by-one mistakes or version skew would break policy loading.

Study notes:
- Read this as layered parsing: byte primitives -> typed fields -> structured tables -> profile assembly -> post-parse validation.
- Watch optional sections carefully (`tags`, `perms`, `policydb`, `data`, `caps64`, `capsx`); absence is often valid and mapped to defaults/null objects.

## `sources/bpf-next/security/apparmor/policy_unpack_test.c`
Purpose: KUnit coverage for the exported AppArmor unpacking primitives, especially bounds checks and pointer rollback semantics.

Important symbols/configuration:
- `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")` pulls in the visibility-exported helpers.
- `build_aa_ext_struct()` constructs an in-memory packed stream with `AA_NAME`, `AA_STRING`, `AA_U32`, `AA_U64`, `AA_BLOB`, and `AA_ARRAY` records.
- Tests cover `aa_inbounds`, `aa_unpack_array`, `aa_unpack_blob`, `aa_unpack_str`, `aa_unpack_strdup`, `aa_unpack_nameX`, `aa_unpack_u16_chunk`, `aa_unpack_u32`, `aa_unpack_u64`, `aa_unpack_X`.

Dependencies:
- Depends on `policy_unpack.h` exports marked via `VISIBLE_IF_KUNIT`/`EXPORT_SYMBOL_IF_KUNIT`.
- Uses unaligned helpers and KUnit allocators/assertions.

Integration role:
- Verifies the parser building blocks used by `policy_unpack.c`, especially that failure paths restore `e->pos` and that name/code matching behaves as expected.

Risks:
- Fixture layout is hand-encoded via offsets/macros; if format tags or lengths change, tests can become brittle.
- Some tests intentionally move `e->end` beyond allocated memory and rely on address comparison only; those are safe only because the test never dereferences past the buffer.

Study notes:
- Good entry point for understanding the packed wire format’s micro-structure.
- The tests emphasize the contract that failed unpacks must not advance the stream cursor.

## `sources/bpf-next/security/apparmor/procattr.c`
Purpose: implements AppArmor’s `/proc/<pid>/attr/*`-related helpers for reading labels and parsing `change_hat` writes.

Important symbols/configuration:
- `aa_getprocattr()` renders a label into a userspace string with optional newline, enforcing namespace visibility.
- `split_token_from_name()` parses `<hex-token>^<hat-name>` input.
- `aa_setprocattr_changehat()` tokenizes one or more NUL-separated hat names and calls `aa_change_hat()`.

Dependencies:
- Uses namespace visibility and label formatting from `policy_ns`/label code, plus domain transition support.
- Depends on `setprocattr` supplying NUL-terminated input.

Integration role:
- Bridges procfs write/read ABI to AppArmor label rendering and hat transitions.

Risks:
- Hat parsing has a hardcoded limit of 16 names.
- Empty or malformed token/name inputs are rejected early; correctness depends on userspace respecting the expected tokenized format.

Study notes:
- The read path is mostly visibility + formatting; the write path is mostly ABI parsing for `change_hat`.

## `sources/bpf-next/security/apparmor/resource.c`
Purpose: AppArmor mediation for `setrlimit` and profile-driven rlimit transitions.

Important symbols/configuration:
- `aa_map_resource()` maps policy resource indices through architecture-specific `rlim_map`.
- `aa_task_setrlimit()` enforces either same-label rlimit policy or `CAP_SYS_RESOURCE` for cross-label changes.
- `__aa_transition_rlimits()` reapplies controlled limits when a task’s label changes.
- `aa_sfs_entry_rlimit[]` exposes rlimit mask info in AppArmor’s securityfs/sysfs-style interface.

Dependencies:
- Uses AppArmor audit, capability checks, per-profile `rules->rlimits`, task labels, and kernel `struct rlimit`.
- `rlim_names.h` provides printable resource names.

Integration role:
- Connects policy-unpacked `rlimits` from `policy_unpack.c` to runtime enforcement and transition-time rebasing.

Risks:
- Bitmask uses `1 << resource`; correctness assumes `resource` is within `RLIM_NLIMITS`.
- Transition logic mutates current task signal limits directly and must stay consistent with kernel rlimit semantics, especially `RLIMIT_CPU`.

Study notes:
- Enforcement is per-profile but routed through label iteration helpers, so stacked/compound labels matter.

## `sources/bpf-next/security/apparmor/secid.c`
Purpose: manages AppArmor security IDs (`secid`) and secctx conversions for LSM interoperability.

Important symbols/configuration:
- `aa_secids` is an `xarray` mapping secid -> `aa_label *`, starting at `AA_FIRST_SECID = 2`.
- Conversion APIs: `apparmor_secid_to_secctx`, `apparmor_lsmprop_to_secctx`, `apparmor_secctx_to_secid`, `apparmor_release_secctx`.
- Allocation/free: `aa_alloc_secid`, `aa_free_secid`.

Dependencies:
- Uses AppArmor label parsing/printing against `root_ns`, LSM `lsm_context`/`lsm_prop`, and xarray locking.

Integration role:
- Provides the LSM-facing secid/secctx bridge used by generic security infrastructure and cross-LSM consumers.

Risks:
- Comments note labels are not pinned by secid refs; lifetime depends on label replacement/free logic staying correct.
- `apparmor_secctx_to_secid()` parses a label but visible code does not drop the returned label ref after reading `label->secid`, so lifetime/refcount behavior should be checked in surrounding APIs.

Study notes:
- `apparmor_display_secid_mode` toggles whether printable secctx includes mode flags.
- Replacement semantics are intended to preserve secid identity across label replacement.

## `sources/bpf-next/security/apparmor/stacksplitdfa.in`
Purpose: embedded serialized DFA blob, likely used as generated/matched automaton input for AppArmor path/stack splitting logic.

Important symbols/configuration:
- The file is raw byte data, beginning with a comment-like pattern description and then a large hex array.
- No C symbols are defined here; it is tooling/binary-format input rather than executable logic.

Dependencies:
- Consumable only by code/generation paths not shown here; likely tied to AppArmor DFA unpack/match tooling.

Integration role:
- Serves as ABI-relevant binary data: changes alter automaton contents without changing parser code.

Risks:
- Opaque binary blobs are hard to review manually; regeneration provenance matters.
- Endianness/layout assumptions must stay aligned with the consumer.

Study notes:
- Treat this as generated artifact or embedded test/resource data, not hand-maintained source logic.

## `sources/bpf-next/security/apparmor/task.c`
Purpose: task-level AppArmor label operations plus ptrace and user-namespace permission checks.

Important symbols/configuration:
- Label mutation APIs: `aa_get_task_label`, `aa_replace_current_label`, `aa_set_current_onexec`, `aa_set_current_hat`, `aa_restore_previous_label`.
- Ptrace mediation: `aa_may_ptrace`, `profile_ptrace_perm`, `profile_tracer_perm`, `profile_tracee_perm`, `audit_ptrace_cb`.
- User namespace mediation: `aa_profile_ns_perm`, `audit_ns_cb`, `get_current_exe_path`.

Dependencies:
- Uses task credential replacement, AppArmor task context (`onexec`, `previous`, `token`, `nnp`), path formatting, label/rules lookup, capability fallback, and audit.

Integration role:
- Central runtime bridge between task credential changes and AppArmor policy, especially for hats, exec transitions, ptrace, and namespace create permissions.

Risks:
- Credential replacement paths must preserve label refs correctly under races with label replacement.
- `get_current_exe_path()` returns early on `aa_path_name()` failure without `fput()`/`path_put()` in visible code, which is a cleanup risk worth verifying.
- Ptrace mediation has dual behavior: explicit ptrace rules if present, capability fallback otherwise.

Study notes:
- Hat handling is stateful in `aa_task_ctx`; restore is token-gated and clears transition state.
- Namespace audit includes executable path capture, which adds useful forensic context but also another failure point.

## `sources/bpf-next/security/bpf/Makefile`
Purpose: build rule for the BPF LSM component.

Important symbols/configuration:
- `obj-$(CONFIG_BPF_LSM) := hooks.o`

Dependencies:
- Entire directory only contributes when `CONFIG_BPF_LSM` is enabled.

Integration role:
- Minimal build glue that registers the BPF LSM hook implementation.

Risks:
- None in logic; the key point is configuration gating.

Study notes:
- This is intentionally tiny because most behavior lives in generic BPF/LSM infrastructure and `hooks.c`.

## `sources/bpf-next/security/bpf/hooks.c`
Purpose: registers the BPF LSM as a real LSM provider and installs hook dispatch entries.

Important symbols/configuration:
- `bpf_lsm_hooks[]` is auto-expanded from `linux/lsm_hook_defs.h`, mapping each hook to `bpf_lsm_<hook>`.
- Adds explicit `inode_free_security -> bpf_inode_storage_free`.
- `bpf_lsmid`, `bpf_lsm_init()`, `bpf_lsm_blob_sizes`, and `DEFINE_LSM(bpf)` wire it into LSM init.
- Blob sizing reserves inode storage for `struct bpf_storage_blob`.

Dependencies:
- Depends on generic LSM registration and BPF LSM hook shims from `<linux/bpf_lsm.h>`.

Integration role:
- This is the registration layer that makes eBPF-implemented LSM programs active and allocates needed inode-side storage.

Risks:
- Hook coverage is generated from the master hook list, so signature drift between hook defs and `bpf_lsm_*` wrappers would break build/runtime.

Study notes:
- The only hand-added hook is inode security blob cleanup; everything else is macro-generated.

## `sources/bpf-next/security/commoncap.c`
Purpose: the default “capability” LSM implementation, covering capability checks, exec-time file capabilities, xattr capability conversion, setuid fixups, prctl capability controls, and related permission hooks.

Important symbols/configuration:
- Core checks: `cap_capable_helper`, `cap_capable`, `cap_ptrace_access_check`, `cap_ptrace_traceme`, `cap_capset`.
- File capability/xattr handling: `cap_inode_getsecurity`, `cap_convert_nscap`, `get_vfs_caps_from_disk`, `get_file_caps`.
- Exec credential derivation: `cap_bprm_creds_from_file`, `handle_privileged_root`, `bprm_caps_from_vfs_caps`.
- UID transition handling: `cap_task_fix_setuid`, `cap_emulate_setxuid`.
- Other hooks: xattr set/remove, scheduler/nice/ioprio, `task_prctl`, low mmap, VM memory, killpriv.
- LSM registration is under `CONFIG_SECURITY`; KUnit inclusion is gated by `CONFIG_SECURITY_COMMONCAP_KUNIT_TEST`.

Dependencies:
- Heavy use of creds, user namespaces, vfs xattrs, idmapped mounts, tracepoints, securebits, key/capability helpers, and the LSM hook framework.

Integration role:
- This is the baseline capability security module that other LSMs layer alongside. It also performs important ABI translation for `security.capability` xattrs across user namespaces and mount idmaps.

Risks:
- Extremely policy-critical and stateful: exec-time capability composition, securebits, ambient caps, and idmapped xattr conversion are all subtle.
- Namespace-root logic (`kuid_root_in_ns`, `vfsuid_root_in_currentns`) directly affects capability exposure across mounts and namespaces.
- Capability/xattr conversion paths allocate transformed buffers and depend on callers to handle ownership correctly.

Study notes:
- The file splits naturally into: capability checks, filesystem capability xattr translation, exec credential construction, setuid fixups, and LSM registration.
- Watch the distinction between v2/v3 capability xattrs and between current namespace vs filesystem namespace root mappings.

## `sources/bpf-next/security/commoncap_test.c`
Purpose: KUnit tests for namespace-root helper logic embedded in `commoncap.c`.

Important symbols/configuration:
- Tests `vfsuid_root_in_currentns()` and `kuid_root_in_ns()`.
- `create_test_user_ns_with_mapping()` builds minimal synthetic `user_namespace` objects with hand-populated UID/GID extent maps.
- Compiled only when `CONFIG_SECURITY_COMMONCAP_KUNIT_TEST` is enabled, and only works because `commoncap_test.c` is textually included into `commoncap.c`.

Dependencies:
- Depends on internal static helpers from `commoncap.c`, KUnit, namespace structs, uid/gid mapping layout, and refcount initialization.

Integration role:
- Gives direct regression coverage for the namespace ownership logic that drives capability xattr interpretation.

Risks:
- The tests construct partial/mock `user_namespace` objects, so they validate the specific mapping helpers rather than full kernel namespace lifecycle behavior.
- Inclusion-based testing ties test source tightly to the production translation unit.

Study notes:
- The key behavioral point is that a parent namespace root can also “own” descendant namespaces during upward traversal.

## `sources/bpf-next/security/device_cgroup.c`
Purpose: implements legacy device cgroup access control plus optional BPF cgroup device hook composition.

Important symbols/configuration:
- State: `struct dev_cgroup`, `struct dev_exception_item`, `enum devcg_behavior`.
- Rule management: `dev_exception_add/rm/clean`, `dev_exceptions_copy/move`.
- Matching/validation: `match_exception`, `match_exception_partial`, `verify_new_ex`, `parent_has_perm`, `parent_allows_removal`, `revalidate_active_exceptions`, `propagate_exception`.
- User-facing control file path: `devcgroup_update_access`, `devcgroup_access_write`, `devcgroup_seq_show`, `dev_cgroup_files[]`.
- Runtime check: `devcgroup_check_permission()` first runs `BPF_CGROUP_RUN_PROG_DEVICE_CGROUP`, then legacy logic if enabled.

Dependencies:
- Uses cgroup core CSS lifecycle, RCU, mutexes, seq_file, and optionally BPF cgroup device programs.

Integration role:
- Enforces hierarchical device access policy in cgroup v1-style interface, while composing with BPF-based policy when configured.

Risks:
- Hierarchy semantics are subtle: default allow/deny flips the meaning of exception lists.
- Concurrency depends on correct pairing of `devcgroup_mutex` and RCU list traversal.
- Parsing of `allow`/`deny` strings is manual and security-sensitive.

Study notes:
- The three key hierarchy behaviors are parent validation, revalidation after parent changes, and propagation of new restrictions.
- Legacy and BPF checks are combined, not mutually exclusive.

## `sources/bpf-next/security/inode.c`
Purpose: implements `securityfs`, the pseudo-filesystem exposing security/LSM control and status files.

Important symbols/configuration:
- Filesystem plumbing: `securityfs_fill_super`, `securityfs_get_tree`, `securityfs_init_fs_context`, `fs_type`.
- Creation/removal APIs: `securityfs_create_file`, `securityfs_create_dir`, `securityfs_create_symlink`, `securityfs_remove`.
- Inode cleanup: `securityfs_free_inode`.
- Under `CONFIG_SECURITY`, creates `/sys/kernel/security/lsm` via `lsm_read()`.

Dependencies:
- Uses VFS helpers like `simple_fill_super`, `simple_pin_fs`, `simple_start_creating`, `simple_recursive_removal`, and the global LSM id list from `lsm.h`.

Integration role:
- Shared infrastructure used by integrity/EVM and other security subsystems to publish runtime knobs and status.

Risks:
- Mount pinning/release must remain balanced, especially for root-level entries.
- `lsm_read()` lazily builds a static comma-separated list once; visible code assumes active LSM names never need regeneration.

Study notes:
- `securityfs_create_dentry()` is the core primitive; the exported helpers are thin wrappers.
- Root-level entries pin the filesystem mount automatically.

## `sources/bpf-next/security/integrity/Kconfig`
Purpose: top-level Kconfig for the integrity subsystem and its major feature toggles.

Important symbols/configuration:
- Root option: `INTEGRITY`.
- Signature/key options: `INTEGRITY_SIGNATURE`, `INTEGRITY_ASYMMETRIC_KEYS`, `INTEGRITY_TRUSTED_KEYRING`, `INTEGRITY_PLATFORM_KEYRING`, `INTEGRITY_MACHINE_KEYRING`, `INTEGRITY_CA_MACHINE_KEYRING`, `INTEGRITY_CA_MACHINE_KEYRING_MAX`.
- Platform loading toggles: `LOAD_UEFI_KEYS`, `LOAD_IPL_KEYS`, `LOAD_PPC_KEYS`.
- Audit toggle: `INTEGRITY_AUDIT`.
- Includes child trees: `security/integrity/ima/Kconfig` and `security/integrity/evm/Kconfig`.

Dependencies:
- Pulls in keys, crypto, X.509 parser, firmware/platform keyring prerequisites, and architecture-specific loaders.

Integration role:
- Controls which integrity components and keyring policies are built, including whether EVM/IMA can use asymmetric signatures and platform keys.

Risks:
- Several options alter trust boundaries, especially trusted keyring restrictions and machine/platform keyring behavior.
- Some help text warns that changing algorithms or trust policies affects existing labeled filesystems or boot flows.

Study notes:
- The integrity subsystem is modular; EVM and IMA are configured beneath this file but share these top-level trust primitives.

## `sources/bpf-next/security/integrity/Makefile`
Purpose: build glue for the integrity subsystem and subcomponents.

Important symbols/configuration:
- `obj-$(CONFIG_INTEGRITY) += integrity.o`
- `integrity-y := iint.o` with conditional additions for audit, digsig, asymmetric digsig, platform/machine keyrings, UEFI/IPL/PPC loaders, and `efi_secureboot.o`.
- Explicit note: relative order of `ima/` and `evm/` objects affects LSM order.

Dependencies:
- Driven entirely by Kconfig symbols.

Integration role:
- Defines which integrity support objects exist and preserves ordering-sensitive registration.

Risks:
- Build order matters for LSM ordering of IMA vs EVM.

Study notes:
- This is the map from configuration to concrete integrity feature set.

## `sources/bpf-next/security/integrity/digsig.c`
Purpose: integrity subsystem keyring management and high-level digital signature verification dispatch.

Important symbols/configuration:
- Keyring cache: `static struct key *keyring[INTEGRITY_KEYRING_MAX]` with names in `keyring_name[]`.
- Lookup/init: `integrity_keyring_from_id`, `integrity_init_keyring`, `__integrity_init_keyring`.
- Verification entry points: `integrity_digsig_verify`, `integrity_modsig_verify`.
- Certificate loading: `integrity_load_x509`, `integrity_load_cert`.
- Restriction behavior depends on `CONFIG_INTEGRITY_TRUSTED_KEYRING` and `CONFIG_IMA_KEYRINGS_PERMIT_SIGNED_BY_BUILTIN_OR_SECONDARY`.

Dependencies:
- Uses kernel keyrings, asymmetric key types, modsig helpers, kernel file reading, and system keyring restriction helpers.

Integration role:
- Central trust/key distribution layer used by EVM and IMA for signature verification.

Risks:
- Keyring restriction policy is configuration-sensitive and security-critical.
- Lazy keyring lookup caches `request_key()` results; error handling leaves NULL on failure and retries later.

Study notes:
- Signature version dispatch is based on `sig[1]`: v1 legacy, v2 regular asymmetric, v3 file-id-based asymmetric.

## `sources/bpf-next/security/integrity/digsig_asymmetric.c`
Purpose: asymmetric signature verification backend used by the integrity subsystem.

Important symbols/configuration:
- `request_asymmetric_key()` resolves key IDs like `id:%08x`, checks the blacklist keyring first, and searches either a specific keyring or global request path.
- `asymmetric_verify()` parses `signature_v2_hdr`, selects encoding based on public key algorithm, and calls `verify_signature()`.
- `calc_file_id_hash()` and `asymmetric_verify_v3()` implement version-3 IMA/EVM signatures that sign an `ima_file_id` hash rather than raw digest bytes.

Dependencies:
- Uses asymmetric keys, public-key crypto, hash algorithm tables, and blacklist keyring helpers.

Integration role:
- Supplies the algorithm-specific verification work beneath `integrity_digsig_verify()`.

Risks:
- Accepts only a known set of public-key encodings (`rsa`, `ecdsa-*`, `ecrdsa`).
- Signature header validation is strict; malformed sizes or unsupported algorithms fail early.
- V3 verification depends on exact `ima_file_id` layout and allowed xattr types.

Study notes:
- The main conceptual split is direct digest signature (v2) vs “hash of file-id structure” signature (v3).

## `sources/bpf-next/security/integrity/efi_secureboot.c`
Purpose: queries and caches EFI secure boot state for integrity policy decisions.

Important symbols/configuration:
- `get_sb_mode()` asks EFI runtime services for secure boot mode and logs enabled/disabled/unknown.
- `arch_get_secureboot()` lazily initializes from `arch_efi_boot_mode` or EFI query and returns boolean enabled/disabled.

Dependencies:
- Depends on EFI runtime support, architecture override `arch_efi_boot_mode`, and secure boot helpers.

Integration role:
- Used by integrity/EVM init paths to suppress insecure modes such as `evm=fix` under secure boot.

Risks:
- Comments explicitly warn against calling too early; EFI queries can hang if invoked at the wrong init stage.

Study notes:
- Result is cached after first evaluation.

## `sources/bpf-next/security/integrity/evm/Kconfig`
Purpose: Kconfig for the Extended Verification Module.

Important symbols/configuration:
- Root option: `EVM`.
- Behavior toggles: `EVM_ATTR_FSUUID`, `EVM_EXTRA_SMACK_XATTRS`, `EVM_ADD_XATTRS`, `EVM_LOAD_X509`.
- Certificate path string: `EVM_X509_PATH`.

Dependencies:
- Pulls in keys, encrypted keys, HMAC/SHA1/hash info, security path hooks, and optionally trusted keyring support.

Integration role:
- Controls whether EVM is built, whether HMAC includes filesystem UUID, whether extra protected xattrs can be added at runtime, and whether the `.evm` keyring is populated from a configured X.509 file.

Risks:
- Help text warns that changing HMAC input set requires relabeling existing filesystems.
- Runtime xattr extensibility (`EVM_ADD_XATTRS`) widens configuration surface.

Study notes:
- `EVM_ATTR_FSUUID` directly changes the HMAC input material.

## `sources/bpf-next/security/integrity/evm/Makefile`
Purpose: build glue for EVM.

Important symbols/configuration:
- `obj-$(CONFIG_EVM) += evm.o`
- Base objects: `evm_main.o evm_crypto.o evm_secfs.o`
- Optional POSIX ACL support: `evm-$(CONFIG_FS_POSIX_ACL) += evm_posix_acl.o`

Dependencies:
- Fully Kconfig-driven.

Integration role:
- Defines the EVM binary composition and whether ACL helper logic is linked.

Risks:
- None beyond config-driven feature presence.

Study notes:
- Core behavior is split cleanly into policy/hooks, crypto/HMAC, and securityfs UI.

## `sources/bpf-next/security/integrity/evm/evm.h`
Purpose: shared EVM internal declarations, flags, and blob layout.

Important symbols/configuration:
- Initialization flags: `EVM_INIT_HMAC`, `EVM_INIT_X509`, `EVM_ALLOW_METADATA_WRITES`, `EVM_SIGV3_REQUIRED`, `EVM_SETUP_COMPLETE`.
- Per-inode cache: `struct evm_iint_cache` with `flags`, `evm_status`, and `metadata_inode`.
- Blob access helper: `evm_iint_inode()` offsets into `inode->i_security` using `evm_blob_sizes.lbs_inode`.
- Exported globals/prototypes: `evm_initialized`, `evm_hmac_attrs`, `evm_config_xattrnames`, crypto/update/init helpers.

Dependencies:
- Includes xattr/security headers and shared integrity definitions.

Integration role:
- Defines the ABI between EVM source files and between EVM and generic LSM blob allocation.

Risks:
- `evm_iint_inode()` assumes EVM’s blob is placed after any earlier inode security blobs; that depends on LSM blob sizing/order.

Study notes:
- The flags model separates “key loaded”, “metadata writes allowed”, and “setup complete”.

## `sources/bpf-next/security/integrity/evm/evm_crypto.c`
Purpose: calculates EVM HMACs or hashes over protected metadata, manages the HMAC key, and updates `security.evm`.

Important symbols/configuration:
- Key handling: `evm_set_key`, `evm_init_key`, static `evmkey[]`, `EVMKEY`.
- Crypto contexts: `init_desc()`, `hmac_tfm`, `evm_tfm[]`.
- Metadata inclusion: `hmac_add_misc()` mixes inode number/generation, UID/GID in init user namespace, mode, and optional filesystem UUID.
- Main workhorses: `evm_calc_hmac_or_hash`, `evm_calc_hmac`, `evm_calc_hash`, `evm_update_evmxattr`, `evm_init_hmac`.
- `EVM_ATTR_FSUUID` behavior is controlled via `evm_hmac_attrs`.

Dependencies:
- Uses xattr enumeration from `evm_config_xattrnames`, VFS xattr reads, shash crypto API, encrypted key payloads, and EVM inode cache.

Integration role:
- Provides the cryptographic core behind EVM verification and post-mutation xattr regeneration.

Risks:
- HMAC input set is security-critical; changes break label compatibility.
- Only filesystems in `init_user_ns` are supported for HMAC/hash calculation in visible code.
- Portable signature behavior differs from HMAC and regular digsig by excluding inode/generation and requiring IMA presence.

Study notes:
- `evm_calc_hmac_or_hash()` is the central routine; read it together with `evm_main.c` verification logic.
- Metadata-stacking support stores inode attributes into `iint->metadata_inode` when `d_real()` differs.

## `sources/bpf-next/security/integrity/evm/evm_main.c`
Purpose: main EVM policy/hook implementation for protecting metadata/xattrs, verifying `security.evm`, and integrating as an LSM.

Important symbols/configuration:
- Init/config: `evm_initialized`, `evm_hmac_attrs`, `evm_init_config`, `evm_set_fixmode`, `evm_key_loaded`, `evm_hmac_disabled`, `evm_sigv3_required`.
- Verification: `evm_verify_hmac`, `evm_verifyxattr`, `evm_verify_current_integrity`.
- Protected-xattr logic: `evm_protected_xattr`, `evm_read_protected_xattrs`.
- Mutation guards: `evm_inode_setxattr`, `evm_inode_removexattr`, `evm_inode_set_acl`, `evm_inode_setattr`, `evm_protect_xattr`.
- Post-mutation updates: `evm_inode_post_setxattr`, `evm_inode_post_removexattr`, `evm_inode_post_setattr`, `evm_fix_hmac`.
- New-file and copy-up handling: `evm_inode_init_security`, `evm_post_path_mknod`, `evm_inode_copy_up_xattr`, `evm_file_release`.
- Registers many inode/file/path hooks in `evm_hooks[]`; `DEFINE_LSM(evm)` declares blob sizes and late init.

Dependencies:
- Uses EVM crypto, integrity keyrings, audit, xattr/VFS helpers, LSM hook framework, secure boot, and optional POSIX ACL support.

Integration role:
- This is the policy engine connecting metadata changes to verification status, denial rules, audit, and automatic `security.evm` maintenance.

Risks:
- Many exceptions are state- and mode-dependent: fix mode, unsupported filesystems, immutable portable signatures, missing HMAC keys, new-file markers, pseudo-filesystems.
- Verification cache in `evm_iint_cache` must be invalidated correctly on all relevant metadata/xattr changes.
- Security stance changes materially based on whether HMAC or X.509 keys are loaded and whether `EVM_ALLOW_METADATA_WRITES` is set.

Study notes:
- The core flow is: verify current integrity before mutation, deny or allow based on status, then recompute/reset `security.evm` after successful mutation.
- Portable signatures are intentionally immutable and treated differently from HMACs and regular digsigs.

## `sources/bpf-next/security/integrity/evm/evm_posix_acl.c`
Purpose: tiny helper identifying POSIX ACL xattr names.

Important symbols/configuration:
- `posix_xattr_acl()` returns true for `XATTR_NAME_POSIX_ACL_ACCESS` or `XATTR_NAME_POSIX_ACL_DEFAULT`.

Dependencies:
- Uses xattr name constants from the kernel.

Integration role:
- Lets EVM treat ACL xattrs as metadata changes even though they are not `security.*` xattrs.

Risks:
- String-based matching is simple but must stay aligned with canonical ACL xattr names.

Study notes:
- This helper exists only when `CONFIG_FS_POSIX_ACL` builds the companion object.

## `sources/bpf-next/security/integrity/evm/evm_secfs.c`
Purpose: securityfs control plane for EVM initialization state and optional runtime addition of protected xattrs.

Important symbols/configuration:
- `/sys/kernel/security/integrity/evm/evm`: `evm_read_key`, `evm_write_key`.
- Optional `/sys/kernel/security/integrity/evm/evm_xattrs`: `evm_read_xattrs`, `evm_write_xattrs`, compiled under `CONFIG_EVM_ADD_XATTRS`.
- `evm_init_secfs()` creates the directory, control file, symlink, and optional xattr file.

Dependencies:
- Uses securityfs, audit, capability checks, `evm_initialized` flags, and `evm_config_xattrnames`.

Integration role:
- Runtime bootstrap/UI layer for signaling key load completion, enabling HMAC mode, toggling metadata writes, and extending the protected xattr set if configured.

Risks:
- `evm_write_key()` changes global security mode; it must reject invalid flag combinations and repeated setup.
- Dynamic xattr-list extension is append-only and security-sensitive; locking/comments note readers traverse it locklessly.

Study notes:
- Writing `"."` to `evm_xattrs` locks the list and changes file mode to read-only.
- The top-level symlink exposes `securityfs` state at a legacy-friendly path.

## `sources/bpf-next/security/integrity/iint.c`
Purpose: integrity subsystem shared support for securityfs directory creation and deferred key loading.

Important symbols/configuration:
- Global `integrity_dir`.
- `integrity_kernel_read()` wraps `__kernel_read()` without normal security/locking checks.
- `integrity_load_keys()` loads IMA X.509 keys and, if IMA X.509 auto-load is disabled, EVM X.509 keys.
- `integrity_fs_init()` / `integrity_fs_fini()` manage `/sys/kernel/security/integrity`.

Dependencies:
- Uses securityfs and external `ima_load_x509()` / `evm_load_x509()` functions.

Integration role:
- Shared bootstrap layer used by EVM and likely IMA to place common files under `securityfs` and to populate trust material once rootfs is ready.

Risks:
- `integrity_kernel_read()` intentionally bypasses usual checks; callers must be trusted internal paths.
- `integrity_fs_fini()` only removes the directory when empty.

Study notes:
- This file is infrastructure, not policy; it wires together the integrity subtree and late key loading.
