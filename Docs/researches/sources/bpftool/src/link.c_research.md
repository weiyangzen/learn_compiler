# Research: sources/bpftool/src/link.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/link.c`
- Purpose: implements `bpftool link` show/list/pin/detach, including rich formatting for many link subtypes such as tracing, cgroup, iter, netfilter, tcx/netkit, kprobe/uprobe multi, perf-event, and struct_ops.
- Important symbols/config: `link_parse_fd()` resolves links by `id` or pinned path; `do_show_link()` performs the multi-stage `bpf_link_get_info_by_fd()` dance, allocating subtype-specific buffers when the kernel reports variable-length payloads; JSON/plain emitters are split by subtype.
- Dependencies/integration: uses shared object tables (`build_pinned_obj_table`, refs table emission), kernel symbol loading via `dump_data dd`, and helper renderers from `main.h`/`json_writer.h`. It also reads kernel config via `read_kernel_config()` to account for x86 IBT when matching kprobe addresses.
- Risks/study notes: `show_kprobe_multi_json()` and `show_kprobe_multi_plain()` increment `j` with `if (j++ == info->kprobe_multi.count)` after indexing `data[j]`, which can advance to out-of-bounds before loop exit; pinned-path reporting inherits the `build_pinned_obj_table()` concern from `common.c`; display logic is subtype-heavy and easy to desynchronize from kernel `bpf_link_info` layout changes.
