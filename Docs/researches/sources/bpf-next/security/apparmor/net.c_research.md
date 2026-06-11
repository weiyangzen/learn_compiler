# Research: sources/bpf-next/security/apparmor/net.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/net.c`
- Purpose: generic network mediation and audit formatting for non-filesystem sockets plus secmark checks; Unix-domain specifics are delegated to `af_unix`.
- Important symbols: `aa_sfs_entry_network*`, `audit_net_cb`, `aa_do_perms`, `aa_match_to_prot`, `aa_profile_af_perm`, `aa_af_perm`, `aa_sk_perm`, `aa_sock_file_perm`, `apparmor_secmark_check`.
- Permission model: matches `(address family, socket type, protocol)` through DFA states, supports early permission resolution via `AA_CONT_MATCH`, and applies final mode/audit behavior with `aa_do_perms`.
- Dependencies: audit helpers from `lib.c`, label/profile iteration, socket context labels from `lsm.c`, policy DB/DFA traversal, optional secmark support using label parsing from `label.c`.
- Integration role: sits behind `lsm.c` socket hooks for AF-based checks and secmark enforcement; exports sysfs feature descriptors via `aa_sfs_entry_network`.
- Risks: mixed policy paths for PF_UNIX versus generic AF sockets; secmark rules lazily initialize `secid` from label strings, so policy/audit behavior depends on successful parse; `aa_label_sk_perm` skips mediation when target socket carries `kernel_t`.
- Study notes: understand `aa_match_to_prot` first; it is the compact representation of network rule matching. Then read `aa_do_perms` for how rule states become authorization results.
