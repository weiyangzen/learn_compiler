# Research: sources/bpf-next/kernel/bpf/btf.c

Source group: `group-003900-81b965a13813`
Grouped report: `Docs/researches/groups/group-003900-81b965a13813_research.md`

## `sources/bpf-next/kernel/bpf/btf.c`
Purpose: main kernel-side BTF implementation. It owns BTF object parsing, validation, ID/lifetime management, pretty-printing, CO-RE/type matching helpers, program-context/type verification, kfunc/dtor/struct_ops registration, and module/vmlinux BTF integration.

Important symbols/configuration:
- `struct btf`: canonical in-kernel BTF container; tracks raw data, parsed type table, resolved type/size caches, split-BTF linkage (`base_btf`, `start_id`, `start_str_off`), object ID, refcount, kfunc/dtor/struct metadata, and optional layout/base-id remap state.
- Verifier pipeline: `btf_parse_hdr()`, `btf_parse_str_sec()`, `btf_parse_layout_sec()`, `btf_parse_type_sec()`, `btf_check_all_metas()`, `btf_check_all_types()`, `btf_resolve()`. Resolution is DFS-based with `visit_states`, `resolve_vertex`, `MAX_RESOLVE_DEPTH`.
- Per-kind dispatch: `struct btf_kind_operations` plus `kind_ops[]` implements `check_meta`, `resolve`, member checks, logging, and display for each BTF kind.
- Object/show path: `struct btf_show`, `btf_type_seq_show_flags()`, `btf_type_snprintf_show()`, safe-copy logic via `btf_show_obj_safe()` to avoid unsafe kernel dereferences while printing.
- Field-introspection path: `btf_parse_fields()`, `btf_find_*()` helpers, `btf_check_and_fixup_fields()` identify special map value fields (`bpf_spin_lock`, kptrs, list/rbtree roots/nodes, refcount, etc.).
- Registration/runtime hooks: `register_btf_kfunc_id_set()`, `register_btf_fmodret_id_set()`, `register_btf_id_dtor_kfuncs()`, `__register_bpf_struct_ops()`, plus module notifier plumbing under `CONFIG_DEBUG_INFO_BTF_MODULES`.
- FD/ID exposure: global `btf_idr`, `btf_new_fd()`, `btf_get_fd_by_id()`, `btf_get_info_by_fd()`, `btf_put()` with RCU free.

Dependencies and integration role:
- Deeply coupled to verifier, map/runtime, module loader, seq_file/sysfs/anon_inode, and BPF UAPI headers.
- Uses shared userspace-side CO-RE relocation definitions from `../tools/lib/bpf/relo_core.h`.
- Serves as the kernel authority for BTF-backed program attach validation (`btf_prepare_func_args()`, `btf_ctx_access()`, `btf_struct_access()`), target-type lookup, and cross-BTF matching.

Risks:
- Very high complexity and many ownership domains: raw BTF memory, module references, IDR publication, RCU teardown, and per-BTF caches must stay synchronized.
- Split/module BTF handling is subtle: `start_id`, `start_str_off`, base remapping, and module unload cache purges are all easy regression points.
- Recursive resolution and struct walking are bounded, but depth/loop bugs can surface as verifier rejects or missed cycles.
- Pretty-printer safety relies on chunked nofault copies; offset/size mistakes here would be security-sensitive.
- CO-RE candidate caches (`vmlinux_cand_cache`, `module_cand_cache`) depend on correct invalidation on module load/unload.

Study notes:
- Good entry points: `btf_parse()`, `btf_parse_vmlinux()`, `btf_parse_module()`, `btf_prepare_func_args()`, `btf_ctx_access()`, `bpf_core_apply()`.
- To understand validation, follow one kind end-to-end through `kind_ops[]`, e.g. `INT`, `ARRAY`, `STRUCT`, `FUNC_PROTO`.
- For map-value special fields, trace `btf_parse_struct_metas()` -> `btf_parse_fields()` -> `btf_check_and_fixup_fields()`.
