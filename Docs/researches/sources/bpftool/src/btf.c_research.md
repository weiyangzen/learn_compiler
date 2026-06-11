# Research: sources/bpftool/src/btf.c

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/src/btf.c`
- Purpose: implements `bpftool btf` subcommands for listing BTF objects and dumping BTF either as raw JSON/text or reconstructed C headers.
- Important symbols/functions: `dump_btf_type`, `dump_btf_raw`, `dump_btf_c`, `dump_btf_kfuncs`, `sort_btf_c`, `merge_btf_files`, `do_dump`, `do_show`, `build_btf_tables`, `show_btf_plain/json`, `do_btf`; constants `KFUNC_DECL_TAG`, `FASTCALL_DECL_TAG`, `MAX_ROOT_IDS`, `MAX_BTF_FILES`.
- Dependencies: libbpf APIs (`btf__*`, `bpf_btf_get_fd_by_id`, `bpf_prog_get_info_by_fd`, `hashmap__*`), UAPI BTF definitions, JSON writer, and globals/helpers from `main.h` such as `json_output`, `json_wtr`, `base_btf`, `refs_table`, `p_err/p_info`, `cmd_select`.
- Integration role: user-facing BTF inspection engine. It can dump BTF from maps/programs/IDs/files, merge multiple split-BTF files against a base, emit `vmlinux.h`-style C declarations, and enumerate kernel/user BTF objects with attached prog/map references.
- Risks: many ABI-sensitive traversals over raw BTF payloads and type kinds. `dump_btf_type` casts appended payloads directly; malformed or unexpected BTF can surface as traversal errors. `dump_btf_kfuncs` uses string-prefix matching on decl tags. Sorting for C dump stability depends on custom ranking/hash heuristics, so output ordering is intentionally synthetic.
- Study notes: key design split is raw structural dump versus C emission through libbpf’s `btf_dump__dump_type`. The file also contains special handling for kernel modules, split-BTF fallback to `/sys/kernel/btf/vmlinux`, and multi-file merge/dedup flow.
