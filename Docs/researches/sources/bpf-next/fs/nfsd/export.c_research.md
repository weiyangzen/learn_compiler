# Research: sources/bpf-next/fs/nfsd/export.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/export.c`
- Purpose: implements knfsd export management and lookup. It maintains two sunrpc cache-backed maps: `svc_export` for client+path export records and `svc_expkey` for client+fsid-to-path resolution, plus parsing/show logic for userspace-fed cache entries.
- Important symbols: `svc_expkey_cache_template` and `svc_export_cache_template` define cache behavior; `expkey_parse()` and `svc_export_parse()` decode mountd/cache messages; `check_export()` enforces exportability constraints; `rqst_exp_get_by_name()`, `rqst_exp_find()`, `exp_rootfh()`, and `exp_pseudoroot()` are the main lookup/filehandle entry points.
- Dependencies/configuration: heavily depends on sunrpc cache helpers (`sunrpc_cache_lookup_rcu`, `cache_check`, `cache_flush`, `cache_register_net`), path/inode helpers (`kern_path`, `path_equal`, `exportfs_may_export`), auth domains, and NFSv4-only optional parsing under `CONFIG_NFSD_V4` (`fsloc_parse`, `secinfo_parse`). Export stats use `percpu_counter`.
- Integration role: this is the bridge between userland export configuration and runtime request authorization. Request paths and fsids resolve through these caches before filehandle verification and access checks elsewhere in nfsd.
- Security/behavior risks: parsing is permissive for unknown trailing tokens in `svc_export_parse()`, by design, so compatibility is favored over strict rejection. Access decisions combine transport security (`check_xprtsec_policy`) and auth flavor checks (`check_security_flavor`); mistakes here are protocol-visible. Lifetime is subtle: export/expkey release is deferred via `queue_rcu_work`, and shutdown relies on `rcu_barrier()` plus `flush_workqueue()`.
- Study notes: track the two-stage lookup path: fsid -> `svc_expkey` -> path -> `svc_export`. Also note `exp_parent()`/`rqst_exp_parent()` walking up dentries for subtree exports, and `svc_export_show()` doubling as both `/exports` and `/export_stats` formatter based on file name.
