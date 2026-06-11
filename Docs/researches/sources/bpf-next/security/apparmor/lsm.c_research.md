# Research: sources/bpf-next/security/apparmor/lsm.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/lsm.c`
- Purpose: AppArmor’s Linux Security Module entrypoint. Registers hook table, owns module parameters/sysctls, buffer pool management, DFA bootstrap, root namespace init, and the main hook implementations for creds, files, mounts, ptrace, sockets, procattrs, signals, userns, and optional io_uring/secmark paths.
- Important symbols: `apparmor_hooks`, `apparmor_blob_sizes`, `DEFINE_LSM(apparmor)`, `common_perm*` helpers, `apparmor_file_open`, `apparmor_socket_*`, `apparmor_get/setprocattr`, `aa_get_buffer`/`aa_put_buffer`, `aa_setup_dfa_engine`, `apparmor_init`.
- Configuration: module params `mode`, `hash_policy`, `export_binary`, `rawdata_compression_level`, `debug`, `audit`, `audit_header`, `lock_policy`, `logsyscall`, `path_max`, `paranoid_load`, `enabled`; many setters gate reads/writes on `apparmor_enabled`, `apparmor_initialized`, and policy admin/view capability.
- Dependencies: virtually every AppArmor subsystem. File/path checks call into `aa_path_perm`/`aa_file_perm`; mounts into `mount.c`; networking into `net.c`/`af_unix`; labels/profiles/namespaces for current-object identities; `nulldfa.in` and `stacksplitdfa.in` bootstrap policy DFAs.
- Integration role: converts kernel hook events into AppArmor permission checks, wires AppArmor into LSM infrastructure, and exposes runtime controls via sysfs/sysctl/module params.
- Risks: large concurrency surface across RCU, percpu caches, spinlocks, and hook contexts that may be atomic; parameter setters enforce nuanced privilege checks; socket peer labeling and Unix-domain cross-linking are stateful and easy to regress; buffer pool heuristics intentionally trade exact accounting for low contention.
- Study notes: start with `apparmor_hooks` to map hook to subsystem. Then read `common_perm*`, file hooks, socket hooks, and init path. `aa_get_buffer`/`aa_put_buffer` are important shared infrastructure for pathname mediation.
