# Research: sources/bpf-next/security/selinux/ss/policydb.c

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/ss/policydb.c`
Purpose: core SELinux policy database serializer/deserializer plus in-memory indexing, validation, and teardown. It turns the binary policy format into `struct policydb`, enforces version/feature compatibility, and writes the structure back out.

Important symbols/configuration: `policydb_compat[]` gates `policyvers` against expected `SYM_NUM`/`OCON_NUM`; `read_f[]`, `write_f[]`, `destroy_f[]`, and `index_f[]` dispatch per-symbol handlers; `policydb_read()` and `policydb_write()` are the main ABI-facing routines; `policydb_index()` builds fast reverse arrays like `class_val_to_struct`; `policydb_bounds_sanity_check()` validates `bounds` chains for users/roles/types; `filename_trans_*`, `range_tr`, `role_tr`, `ocontexts`, and `genfs` are major policy substructures.

Dependencies: heavy use of `symtab`, `hashtab`, `avtab`, `ebitmap`, `context`, MLS helpers, conditional-policy helpers, SID helpers, and kernel endian/memory APIs. `services.c` consumes the indexed structures for access decisions.

Integration role: this is the load/store boundary for SELinux policy state. `services.c` relies on `process_class`, `process_trans_perms`, `type_attr_map_array`, role/type/user/class indexes, booleans, policy capabilities, filename transitions, and object contexts populated here.

Risks: parser correctness is security-critical. Many paths depend on policy version gates; mismatches can silently reject older/newer features. Constraint parsing uses stack-depth validation but is easy to regress. Lifetime handling is intricate, especially for partially built linked/hash structures on error. `type_attr_map_array` bit numbering and filename transition compatibility mode are easy places for off-by-one or format drift bugs.

Study notes: follow `policydb_read()` top-to-bottom once, then cross-reference the paired `*_read`/`*_write` functions. Pay attention to when IDs are 1-based in policy and converted to 0-based array indexes in memory. The file also shows where kernel-required policy symbols are enforced: `"process"`, `"transition"`, and `"dyntransition"`.
