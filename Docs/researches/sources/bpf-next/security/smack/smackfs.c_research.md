# Research: sources/bpf-next/security/smack/smackfs.c

Source group: `group-004203-9cd942961e08`
Grouped report: `Docs/researches/groups/group-004203-9cd942961e08_research.md`

## `sources/bpf-next/security/smack/smackfs.c`

Implements `smackfs`, the pseudo-filesystem control plane for loading and querying Smack policy and networking metadata.

Purpose and integration role:
- Exposes policy/state files such as `load`, `load2`, `cipso`, `ambient`, `netlabel`, `onlycap`, `ptrace`, `syslog`, and per-task variants like `load-self2` and `relabel-self`.
- Initializes filesystem registration and default network labeling state in `init_smk_fs()`.
- Provides the userspace-facing mutation path for rule tables, CIPSO mappings, single-label host tables, ambient label, and ptrace/syslog policy knobs consumed by `smack_lsm.c`.

Important symbols/configuration:
- Inode/file enumeration: `enum smk_inos`, `smk_fill_super()`, `smk_fs_type`.
- Rule parsing/writing: `smk_perm_from_str()`, `smk_fill_rule()`, `smk_parse_long_rule()`, `smk_write_rules_list()`.
- Rule storage mutation: `smk_set_access()` updates or inserts `struct smack_rule` under per-label or per-task rule lists.
- CIPSO/netlabel management: `smk_cipso_doi()`, `smk_set_cipso()`, `smk_unlbl_ambient()`, `smk_write_net4addr()`, `smk_write_net6addr()`.
- RCU-safe list replacement for label lists: `smk_list_swap_rcu()`, used by `onlycap`.
- Build-controlled knobs: `CONFIG_AUDIT` adds `logging`; `CONFIG_SECURITY_SMACK_BRINGUP` adds `unconfined`; `CONFIG_IPV6` adds `ipv6host`.

Dependencies:
- Depends on global Smack state from `smack.h`: `smack_known_list`, `smack_rule_cache`, `smack_onlycap_list`, `smack_known_*`, `smack_enabled`.
- NetLabel/CIPSO configuration APIs: `netlbl_cfg_*`, `smk_netlbl_mls()`, `netlbl_cache_invalidate()`.
- VFS helpers: `simple_fill_super()`, `get_tree_single()`, `seq_file`, `simple_transaction_*`, `kern_mount()`.

Risks and sharp edges:
- Parsing is intentionally permissive in some interfaces and format-sensitive in others; fixed-width and long-label formats coexist.
- Many writes are single-shot only (`*ppos == 0`); callers relying on partial writes will fail.
- Net4/net6 host lists are RCU-read and mutex-write; ordering by mask specificity is semantically important for first-match behavior.
- `smk_write_net6addr()` computes partial masks manually; this path deserves careful review for prefix correctness.
- Several control files can silently clear state on “invalid label” input as a feature (`onlycap`, `unconfined`, `relabel-self` workflows).

Study notes:
- Start with `smk_fill_super()` to see the public API surface, then trace individual file ops.
- For rule semantics, pair `smk_write_rules_list()` with `smk_set_access()` and the consumers in `smack_lsm.c`.
- For networking, read `ambient`, `cipso*`, `netlabel`/`ipv6host`, then compare with receive/send checks in `smack_lsm.c`.
